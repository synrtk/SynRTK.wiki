SYN-RTK (Synerex-RTK)
# 1. App 실행
![image](https://github.com/synrtk/SynRTK/assets/149472847/614deb83-0876-4668-a601-99698647bc4a)  

# 2. App 설정  
## 2.1 Home 화면에서 옵션 설정
![image](https://github.com/synrtk/SynRTK/assets/149472847/d397c8a3-c5f9-4e1b-bf63-3b75f42a7b8f)  
|제목|설정|내용|
|------|---|---|
|Broadcast Status|ON/OFF|USB 또는 Bluetooth, NTRIP 서버와 연결 상태를 브로드캐스팅|
|Broadcast Position|ON/OFF|위성 신호를 수신하여 획득한 위치 정보를 브로드캐스팅|
|Broadcast NMEA|ON/OFF|위성 신호 NMEA 데이터를 브로드캐스팅|
|Connect when starting|ON/OFF| 앱 최초 실행 시, 기존 연결 정보로 연결|
|Move back|ON/OFF|앱 최초 실행 시, Connect when starting 옵션 ON 이고 연결되면, Back으로 앱을 감춤|
|Position Log|텍스트|위치 정보 로그|
|NMEA Log|텍스트|NMEA 데이터 로그|
|Dev Log|텍스트|개발자 로그|  


## 2.2 Satellite 화면은 위성 신호 세기 및 위치 표시
![image](https://github.com/synrtk/SynRTK/assets/149472847/851c1202-a21b-4987-b98e-d4dcd42c60ae)  

# 3. SynRTK 단말 연결
## 3.1 USB로 테블릿과 SYN-RTK 단말 연결 (USB-C to USB-C)  
![image](https://github.com/synrtk/SynRTK/assets/149472847/27ad11f7-2dcc-4ad4-9be2-20564c4966e8)

### 3.1.2  최초연결 시    
>  App 설치, 실행 후 권한 요청들에 대해 모두 허용  
>  USB 권한의 경우, "항상 허용" 선택하여 허용 

![image](https://github.com/synrtk/SynRTK/assets/149472847/5b4b18e0-082d-4751-9ae4-9a998411ebf7)  

### 3.1.2 USB 클릭 -> Connect 버튼 -> Connected 확인
연결이 완료되면 상단 USB 표식이 녹색으로 바뀜  
데이터가 수신되면 청색 깜빡임
![3 1 2](https://github.com/synrtk/SynRTK/assets/149472847/43f70510-9287-43a5-a3a4-a85498858638)|![image](https://github.com/synrtk/SynRTK/assets/149472847/2dd6369e-58ba-428a-99ff-151c43ce97b9)|![image](https://github.com/synrtk/SynRTK/assets/149472847/57647ce5-2d7a-4cc8-b440-5e94dd5a4743)|  
---|---|---|

# 3.2 Bluetooth로 태블릿과 SYN-RTK 단말 연결
- App을 실행시켜 Bluetooth를 실행 (태블릿 Bluetooth가 실행되어 있어야 함)  
![image](https://github.com/synrtk/SynRTK/assets/149472847/8d9986b1-4c25-4029-b49b-70c6683a75be)  

- 최초연결 시  
> 새 기기와 페어링 사용  
- 새 기기와 페어링 클릭  
![image](https://github.com/synrtk/SynRTK/assets/149472847/c3f965d3-97f9-47d9-bc2d-c1bc7f716663)  
- Bluetooth로 페어링 할 기기 선택 후 페어링 클릭  
### 3.2.1 Bluetooth 클릭 -> Connect 버튼 -> Connected 확인  
연결이 완료되면 상단 Bluetooth 표식이 녹색으로 바뀜  
데이터가 수신되면 청색 깜빡임
![image](https://github.com/synrtk/SynRTK/assets/149472847/06b2f509-47fa-4cb7-893c-0430c810cf92)|![image](https://github.com/synrtk/SynRTK/assets/149472847/55583eee-fdbe-4262-9557-e19a96da3a12)|![image](https://github.com/synrtk/SynRTK/assets/149472847/a7d332e1-fd9e-42c1-b671-98acf14e6dea)
---|---|---|

# 4 NTRIP 서버 연결 
NTRIP 클릭  
-> URL/계정/마운트포인트는 입력된 대로 "Connect"만 클릭하여 연결  
-> RTK 상태 Fixed로 바뀌는 것 확인  
(주의: NTRIP은 두 단말에서 동시에 같은 계정 사용 못함)
![image](https://github.com/synrtk/SynRTK/assets/149472847/d0c16364-968f-4696-8f56-61ee5e9c2cd8)|![image](https://github.com/synrtk/SynRTK/assets/149472847/4deb7e79-c7d0-4226-8bb2-c072ad020200)
---|---|