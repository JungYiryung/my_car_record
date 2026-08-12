# my_car_record

### 개발 환경 준비 (Linux)

1. 가상 CAN 인터페이스 생성 - 재부팅할때마다 필요
  ```
  sudo modprobe vcan
  sudo ip link add dev vcan0 type vcan
  sudo ip link set up vcan0
  ```
2. 인터페이스 생성 확인
```
sudo ip link show vcan0
```


