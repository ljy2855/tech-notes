---
title: "L3 (2) — 컨테이너와 Kubernetes 네트워크"
---
1편에선 서버와 스위치의 라우팅부터 Clos, VXLAN/EVPN까지 정리했다. 이번엔 그 물리망 위에 k8s를 올렸을 때 패킷이 어떻게 움직이는지 따라가 보자.

노드끼리 ping이 된다고 Pod끼리 통신되는 건 아니고, Pod IP로 되는 것과 Service로 되는 것도 따로 봐야 한다. (Linux 노드, IPv4 기준)

---

## Pod는 어떻게 노드에 붙나

Pod는 노드와 분리된 **network namespace**를 가진다. 인터페이스, IP, routing table을 따로 두는 Linux 기능이고, k8s 리소스를 묶는 `Namespace`와는 다른 얘기다.

![Pod network namespace와 veth pair로 노드에 연결되는 구조](l3-k8s-pod-veth.png)

- 같은 Pod의 컨테이너(app, sidecar)는 eth0 하나를 같이 쓴다. 그래서 서로 `localhost`로 붙고, 같은 포트에 동시에 listen하면 충돌한다.
- Pod의 eth0은 **veth pair**로 노드 쪽 인터페이스(`lxc...`, `cali...`, `veth...`)와 이어진다. 한쪽에 넣은 프레임이 반대쪽으로 나오는 가상 링크다.
- 같은 노드의 다른 Pod는 netns가 다르니 `localhost`가 아니라 상대 Pod IP로 접근한다. 이 경우 노드 datapath 안에서 끝나고 NIC를 나가지 않는다.

> Pod 하나 = netns 하나 = Pod IP 하나.

노드 쪽 처리 방식은 구현마다 다르다. `docker0` 같은 bridge로 묶기도 하고, Pod별 경로와 eBPF로 처리하기도 한다. `hostNetwork: true`인 Pod는 노드 netns를 그대로 쓰니 여기서 빠진다. ([Kubernetes Pod networking](https://kubernetes.io/docs/concepts/workloads/pods/#pod-networking))

---

## CNI, IPAM, Service 처리는 따로 본다

CNI(Container Network Interface)는 런타임이 플러그인을 불러 Pod를 네트워크에 붙일 때 쓰는 규격이다. 실무에선 Calico, Cilium 같은 구현 전체를 그냥 "CNI"라고 부른다. ([CNI 규격](https://www.cni.dev/docs/spec/))

| 역할 | 하는 일 |
| --- | --- |
| CNI 플러그인 + 노드 에이전트 | Pod 연결, 경로·터널·NetworkPolicy 구성 |
| IPAM | Pod IP와 노드별 대역 할당·회수 |
| kube-proxy 또는 대체 구현 | Service 주소로 온 통신을 backend로 전달 |
| BGP speaker | Pod 대역이나 Service VIP를 라우터에 광고 |

> 한 프로젝트가 여러 역할을 같이 하더라도, 역할은 나눠서 본다.

Cilium을 쓴다고 무조건 VXLAN인 것도 아니고, BGP를 켰다고 Service까지 해결되는 것도 아니다.

---

## 예시 구성

아래는 Cilium 공식 문서의 native routing 그림이다. 이 IP를 계속 쓰고, 왼쪽을 Node A, 오른쪽을 Node B라고 부르겠다.

![두 Kubernetes 노드의 Pod와 native routing 경로를 보여주는 Cilium 공식 그림](cilium-native-routing.png)

| 구분 | Node A | Node B |
| --- | --- | --- |
| Node IP | 192.168.1.1 | 192.168.1.2 |
| Pod 대역 | 10.10.10.0/24 | 10.10.20.0/24 |
| 예시 Pod | Pod A: 10.10.10.1 | Pod B: 10.10.20.1 |

이제 Pod A가 Pod B로 보낸다고 하자. NetworkPolicy는 허용돼 있고, 돌아오는 경로도 있다는 전제다.

---

## Native routing: 감싸지 않고 라우팅

Node A와 B가 같은 L2에 있고 서로의 Pod 대역 경로를 알면 터널 없이 보낼 수 있다.

![native routing에서 노드별 route lookup과 실제 프레임](l3-k8s-native-routing.png)

Node A는 `10.10.20.0/24 via 192.168.1.2`로 Node B를 next hop으로 고르고, Node B는 `10.10.20.1/32 dev lxc1`로 Pod B에 넘긴다.

> next hop을 고르는 것과 목적지 IP를 바꾸는 건 다르다. 바뀌는 건 dst MAC뿐이다.

- 응답도 Node B가 `10.10.10.0/24`로 가는 경로를 알아야 돌아온다.
- 노드가 서로 다른 L3 구간에 있으면 중간 라우터도 Pod 대역을 알아야 한다. 터널을 안 쓰는 대신, 경로 위의 장비가 Pod IP를 라우팅할 수 있어야 한다. ([Cilium Native-Routing](https://docs.cilium.io/en/stable/network/concepts/routing/#native-routing))

경로를 넣는 방법은 직접 설정, 같은 L2 노드끼리 자동 설정, BGP 등 여러 가지다. native routing은 그 경로로 **패킷을 감싸지 않고 보내는 방식**을 가리킬 뿐이다.

---

## VXLAN overlay: 노드가 VTEP이 된다

같은 IP 배치를 VXLAN으로 구성하면 Node A가 원본 패킷을 감싸서 Node B의 Node IP로 보낸다.

![native routing과 VXLAN overlay의 패킷 헤더 비교](l3-k8s-native-vs-vxlan.png)

1편 그림에선 leaf가 VTEP이었지만, 여기선 **k8s 노드가 터널 양 끝**이다. 어떤 Pod 대역이 어느 노드에 있는지는 CNI 에이전트가 k8s API에서 받아 터널 설정에 반영한다. ([Cilium Encapsulation](https://docs.cilium.io/en/stable/network/concepts/routing/#encapsulation))

> 물리망은 Node IP끼리만 통하면 된다. 스위치에 Pod 경로를 넣을 필요가 없다.

대신 챙길 게 두 가지 생긴다.

| 항목 | 내용 |
| --- | --- |
| MTU | 헤더가 50B 늘어난다. underlay MTU가 1500이면 Pod 쪽은 1450 이하로 맞춘다. 작은 ping은 되는데 큰 응답만 멈추면 여기부터 의심한다 ([RFC 7348](https://www.rfc-editor.org/rfc/rfc7348)) |
| 터널 포트 | VXLAN 표준은 UDP 4789지만 Cilium 기본값은 UDP 8472다. 방화벽이나 캡처 필터에서 놓치기 쉽다 ([Cilium 터널 설정](https://docs.cilium.io/en/stable/network/concepts/routing/#configuration)) |

---

## Pod 대역을 leaf에 BGP로 광고하기

native routing을 쓰면서 물리망에서도 Pod 대역을 라우팅하게 하려면 경로를 알려줘야 한다. 노드와 leaf가 BGP 세션을 맺고, 각 노드가 자기 Pod 대역을 광고하는 식이다.

![노드가 Pod 대역을 BGP로 광고하고 leaf routing table에 반영되는 구조](l3-k8s-bgp-podcidr.png)

leaf는 Pod 하나하나의 MAC을 몰라도 된다. 대역과 next hop만 알면, 도착한 노드가 자기 Pod로 넘긴다.

- `/24` 단위로 광고하면 그 안에서 Pod가 생기고 지워져도 leaf 경로는 그대로다. 노드가 죽거나 대역이 바뀌면 그때 광고도 바뀐다. 실제 광고 단위는 CNI·IPAM 설정마다 다르다. ([Cilium PodCIDR 광고](https://docs.cilium.io/en/stable/network/bgp-control-plane/bgp-control-plane-configuration/#pod-cidr-ranges))
- 랙이 여러 개면 다른 leaf까지 fabric으로 경로가 퍼져야 한다. 노드와 세션이 붙었다고 끝이 아니고, 스위치의 광고·수신 정책도 맞춰야 한다.

> BGP 세션 established가 Pod 통신 성공을 뜻하진 않는다.

BGP는 경로를 주고받는 control plane일 뿐이다. 실제 패킷을 Linux routing table이나 eBPF에서 어떻게 처리할지는 datapath 설정 몫이다. Cilium BGP control plane도 광고만 하고 노드 datapath를 대신 만들어 주진 않는다. ([Cilium BGP control plane](https://docs.cilium.io/en/stable/network/bgp-control-plane/bgp-control-plane/))

---

## Service가 있는데 Pod 경로가 왜 필요한가

앱은 보통 Pod IP 대신 Service 이름을 쓴다. Pod가 다시 떠서 IP가 바뀌어도 같은 이름, 같은 ClusterIP로 붙으려는 것이다.

> 그럼 Service가 Pod까지 가는 길도 만들어 주는 거 아닌가?

![Service가 backend를 고르고 Pod 네트워크가 전달하는 흐름](l3-k8s-service-path.png)

ClusterIP `10.96.0.100:80`으로 연결하면 Service 규칙(kube-proxy iptables 모드라면 DNAT)이 backend `10.10.20.1:8080`을 고른다. 그다음 그 Pod까지 가는 건 앞에서 본 native routing이나 overlay 몫이다. Cilium eBPF처럼 backend를 고르는 위치가 달라도 이건 같다. ([Kubernetes Service proxy 동작](https://kubernetes.io/docs/reference/networking/virtual-ips/))

> Service는 어디로 보낼지를, Pod 네트워크는 어떻게 도달할지를 맡는다.

그래서 "Pod끼리 통신돼야 한다"와 "스위치에 Pod 경로를 다 광고해야 한다"는 다른 얘기다. overlay라면 물리망이 Node IP만 알아도 Service가 고른 원격 Pod까지 간다.

selector가 있는 **headless Service**는 ClusterIP 없이 DNS가 Pod IP 목록을 바로 준다. 개별 인스턴스를 구분해야 하는 분산 시스템이나 특정 Pod를 보는 모니터링에서 쓴다. 이때도 DNS는 주소만 알려주고, 실제 전달은 Pod 네트워크가 한다. ([Kubernetes Headless Services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services))

---

## 외부에서 들어오기: MetalLB와 Service VIP

클러스터 밖 client가 들어오는 경우다. MetalLB를 BGP 모드로 쓰면 LoadBalancer VIP(예: `10.100.0.10`)를 `/32`로 leaf에 광고한다. 두 노드가 같은 VIP를 광고하고 leaf에 multipath가 켜져 있으면 ECMP로 나눠 보낸다.

![MetalLB VIP로 들어온 요청이 ECMP와 Service 처리를 거쳐 Pod B까지 가는 경로](l3-k8s-metallb.png)

leaf가 Node A를 골라도, Node A의 Service 처리가 Node B의 Pod B를 backend로 고를 수 있다. 그럼 마지막 구간은 다시 Pod 네트워크를 탄다. ([MetalLB BGP 모드](https://metallb.io/concepts/bgp/))

| externalTrafficPolicy | 동작 |
| --- | --- |
| `Cluster` | 받은 노드가 아무 노드의 backend로나 보낸다 (그림의 경우) |
| `Local` | 로컬 endpoint가 있는 노드만 VIP를 광고하고, 받은 노드는 자기 Pod로만 보낸다. 노드 간 전달은 줄지만 ECMP는 노드 단위라 노드마다 Pod 수가 다르면 Pod 기준으로는 고르게 안 나뉜다 ([MetalLB traffic policy](https://metallb.io/usage/#traffic-policies)) |

Pod 대역 광고와 VIP 광고는 서로를 대신하지 않는다.

| 항목 | Pod 대역 광고 | Service VIP 광고 |
| --- | --- | --- |
| prefix 예 | `10.10.20.0/24` | `10.100.0.10/32` |
| 광고 주체 | CNI의 BGP (예: Cilium) | MetalLB |
| 만드는 경로 | backend Pod까지 | 서비스 진입점까지 |

> Pod 대역 광고는 backend로 가는 길을, VIP 광고는 서비스 입구로 가는 길을 만든다.

그래서 Pod 통신은 VXLAN overlay로 하고 외부 VIP만 BGP로 광고하는 조합도 된다. BGP를 쓴다고 클러스터 전체가 native routing인 건 아니다.

---

## 안 될 때는 주소 종류부터 나눈다

목적지가 Pod IP인지, ClusterIP인지, VIP인지부터 본다. 가까운 것부터 순서대로 시험해서 처음 실패한 단계만 파면 된다.

![목적지 주소 종류별로 실패 지점을 좁혀가는 순서](l3-k8s-troubleshoot.png)

상태 확인용 명령이다. `app` namespace와 `web` Service는 예시다.

```bash
# Node IP와 Pod가 배치된 노드
kubectl get nodes -o wide
kubectl get pods -n app -o wide

# Service 주소와 현재 backend
kubectl get svc web -n app -o wide
kubectl get endpointslices -n app -l kubernetes.io/service-name=web -o wide

# 해당 노드의 host netns에서
ip route get 10.10.20.1
ip route get 192.168.1.2
ip -d link show
```

`ip route get`은 Linux routing table의 판단만 보여준다. eBPF가 먼저 패킷을 잡는 구성에선 CNI 상태와 관측 도구도 같이 봐야 한다.

---

다음 편에서는 한 층 올라가 L4 Transport를 정리해보자.

### 그림 출처

Cilium native routing 그림: Authors of Cilium, [공식 문서](https://docs.cilium.io/en/stable/network/concepts/routing/#native-routing), [원본 소스](https://github.com/cilium/cilium/blob/05252d1810747785afc5cb49a0c61b58eb23354a/Documentation/network/concepts/native_routing.png). [Apache 2.0 라이선스](cilium-images-LICENSE.txt), 이미지 변경 없음.
