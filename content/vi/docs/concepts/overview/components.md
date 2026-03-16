---
title: Các Thành Phần Của Kubernetes
content_type: concept
description: >
  Tổng quan về các thành phần chính của một Kubernetes cluster.
weight: 10
card:
  title: Components of a cluster
  name: concepts
  weight: 20
---

<!-- overview -->

Trang này cung cấp cái nhìn tổng quan về các cấu phần của một Kubernetes cluster.

{{< figure src="/images/docs/components-of-kubernetes.svg" alt="Components of Kubernetes" caption="Các Thành Phần của một Kubernetes cluster" class="diagram-large" clicktozoom="true" >}}

<!-- body -->

## Các Thành Phần Chính

Một Kubernetes cluster bao gồm một hệ thống điều khiển (Control Plane) và một hoặc nhiều Worker Node. Dưới đây là tóm tắt ngắn gọn về các thành phần chính:

### Control Plane

Control Plane quản lý trạng thái tổng thể của cluster. Các thành phần bao gồm:

[kube-apiserver](/docs/concepts/architecture/#kube-apiserver)
: Thành phần server cốt lõi cung cấp Kubernetes HTTP API.

[etcd](/docs/concepts/architecture/#etcd)
: Key-value store có tính nhất quán (consistent) và khả dụng cao (highly-available), dùng để lưu trữ toàn bộ dữ liệu của API server.

[kube-scheduler](/docs/concepts/architecture/#kube-scheduler)
: Tìm kiếm các Pod chưa được gán vào Node nào phân bổ mỗi Pod đến một Node phù hợp.

[kube-controller-manager](/docs/concepts/architecture/#kube-controller-manager)
: Chạy các {{< glossary_tooltip text="Controllers" term_id="controller" >}} để triển khai Kubernetes API.

[cloud-controller-manager](/docs/concepts/architecture/#cloud-controller-manager) (tùy chọn)
: Tích hợp với các cloud provider cung cấp hạ tầng cho cluster.

### Node

Nhằm giúp duy trì các Pod đang hoạt động và cung cấp môi trường chạy (runtime) cho Kubernetes, các thành phần dưới đây được chạy trên mọi Node:

[kubelet](/docs/concepts/architecture/#kubelet)
: Đảm bảo rằng các Pod đang chạy, bao gồm cả các container bên trong chúng.

[kube-proxy](/docs/concepts/architecture/#kube-proxy) (tuỳ chọn)
: Duy trì các network rule trên Node để triển khai {{< glossary_tooltip text="Service" term_id="service" >}}.

[Container runtime](/docs/concepts/architecture/#container-runtime)
: Phần mềm chạy các container. Đọc [Container Runtimes](/docs/setup/production-environment/container-runtimes/) để tìm hiểu thêm.

{{% thirdparty-content single="true" %}}

Cluster của bạn có thể cần thêm phần mềm bổ sung trên mỗi Node. Ví dụ, bạn có thể chạy [systemd](https://systemd.io/) trên một node Linux để giám sát các thành phần chạy trên Node.

## Phần Mở Rộng (Addons)

Các Addon mở rộng chức năng của Kubernetes. Một số ví dụ quan trọng bao gồm:

[DNS](/docs/concepts/architecture/#dns)
: Cung cấp DNS (DNS Resolution) cho toàn cluster.

[Web UI](/docs/concepts/architecture/#web-ui-dashboard) (Dashboard)
: Quản lý cluster thông qua giao diện web.

[Container Resource Monitoring](/docs/concepts/architecture/#container-resource-monitoring)
: Thu thập và lưu trữ các metric của container.

[Cluster-level Logging](/docs/concepts/architecture/#cluster-level-logging)
: Lưu log của container vào một kho log tập trung.

## Sự Linh Hoạt Trong Kiến Trúc

Kubernetes cho phép bạn linh hoạt trong việc deploy và quản lý các thành phần kể trên. Kiến trúc có thể tùy chỉnh phù hợp với nhiều nhu cầu khác nhau, từ môi trường development nhỏ cho đến production quy mô lớn.

Để biết thêm thông tin chi tiết về từng thành phần và các cách cấu hình kiến trúc cluster khác nhau, xem trang [Cluster Architecture](/docs/concepts/architecture/).
