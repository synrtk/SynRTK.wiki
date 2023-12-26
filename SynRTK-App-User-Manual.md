SYN-RTK (Synerex-RTK)
# 1. App 실행
메뉴 -> SynRTK 어플을 선택하여 실행  
![image](https://github.com/synrtk/SynRTK/assets/149472847/db36a474-70f0-457b-9541-a6be3e99aebe)


# 2. App 구성  
2.1 초기화면  
![2](https://github.com/synrtk/SynRTK/assets/149472847/39cc9182-ad7c-4e8d-8660-72d8901b71f7)  

2.2 세부설명  
2.2.1 연결 관련  
- USB 연결, Bluetooth 연결, NTRIP 서버 연결을 할 수 있음.  
![2 2 1](https://github.com/synrtk/SynRTK/assets/149472847/ba17d137-b727-4418-8085-3f229975252c)  

2.2.2 Broadcast 관련
- Broadcast Status (상태 수신)  
![status](https://github.com/synrtk/SynRTK/assets/149472847/848aed24-a095-4264-a4e0-5b2fca98edf8)  

- Broadcast Position (위치 수신)  
![Position](https://github.com/synrtk/SynRTK/assets/149472847/4f951de7-6bf0-4c3c-9423-16e34905e6e1)  

- Broadcast NMEA (NMEA 데이터 수신)  
![NMEA](https://github.com/synrtk/SynRTK/assets/149472847/26800752-c0a1-4c24-9759-1cb70be20b19)

2.2.3 실행 관련
- Connect when starting (App 실행시 자동 연결 여부)  
![2 2 3 1](https://github.com/synrtk/SynRTK/assets/149472847/93b3ecb2-b6d6-4228-b565-1be2325bb555)  

- Move back (연결시 자동으로 홈 이동 기능)  
![2 2 3 2](https://github.com/synrtk/SynRTK/assets/149472847/dc0c37c8-3692-4977-b283-7ee5e161b969)  

2.2.4 Log data 관련
- Position Log (위치에 대한 정보)  
![2 2 4 1](https://github.com/synrtk/SynRTK/assets/149472847/a2db0118-c49e-46ff-97e3-8ab4f55c2195)  
![2 2 4 2](https://github.com/synrtk/SynRTK/assets/149472847/df1a6a88-caca-439c-9922-11668fddbf60)  

2.2.5 NMEA Log 관련
- NMEA 데이터의 텍스트 형식으로 전송되는 화면을 볼 수 있음.  
![2 2 5 1](https://github.com/synrtk/SynRTK/assets/149472847/2a59495a-d621-4c32-8a79-58c01a756cdb)  
![2 2 5 2](https://github.com/synrtk/SynRTK/assets/149472847/83cccb76-c769-4c55-b852-b85e87d52c5f)  

# 3. 연결방법
3.1 USB를 통한 연결 (C to C)  
- SHR-800과 SYN-RTK 제품을 USB(C to C)를 사진과 같이 직접연결  
![3 1](https://github.com/synrtk/SynRTK/assets/149472847/cef48b42-c8bc-48c1-9191-f79c85cc37a6)  

- USB 클릭  
![3 1 2](https://github.com/synrtk/SynRTK/assets/149472847/43f70510-9287-43a5-a3a4-a85498858638)  

- Connect 버튼을 클릭하여 연결  
![3 1 3](https://github.com/synrtk/SynRTK/assets/149472847/829b4ae4-7d2a-4a18-987b-c2acda3e2ee8)  

- 연결완료 사진 (상단에 USB 표식에 녹색등 확인)  
![3 1 4](https://github.com/synrtk/SynRTK/assets/149472847/813235a5-ba5e-4337-a21d-b9217207fe7a)  

# 3.2 Bluetooth를 통한 연결  
- App을 실행시켜 Bluetooth를 실행 (SHR-800 Bluetooth가 실행되어 있어야 함)  
![image](https://github.com/synrtk/SynRTK/assets/149472847/8d9986b1-4c25-4029-b49b-70c6683a75be)  

- 새 기기와 페어링 클릭  
![image](https://github.com/synrtk/SynRTK/assets/149472847/c3f965d3-97f9-47d9-bc2d-c1bc7f716663)  
- Bluetooth로 페어링 할 기기 선택 후 페어링 클릭  
![image](https://github.com/synrtk/SynRTK/assets/149472847/06b2f509-47fa-4cb7-893c-0430c810cf92)
- App으로 다시 돌아와 Bluetooth를 클릭하여 페어링 여부를 확인 후 Connect 버튼을 눌러 연결  
![image](https://github.com/synrtk/SynRTK/assets/149472847/55583eee-fdbe-4262-9557-e19a96da3a12)
- 연결완료: 상단 Bluetooth 아이콘 깜빡임, Connected 확인  
![image](https://github.com/synrtk/SynRTK/assets/149472847/a7d332e1-fd9e-42c1-b671-98acf14e6dea)


# 4 NTRIP (보정정보) 수신  
4.1 수신방법  
- NTRIP를 클릭하여 NTRIP 서버의 주소 및 아이디, 패스워드를 후 Connect 클릭  
![image](https://github.com/synrtk/SynRTK/assets/149472847/d0c16364-968f-4696-8f56-61ee5e9c2cd8)
- 상단에 위치정보로 보정정보 수신 확인  
![image](https://github.com/synrtk/SynRTK/assets/149472847/4deb7e79-c7d0-4226-8bb2-c072ad020200)


5. 수신확인 방법  
5.1 SampleBroadcastReceiver를 통한 확인  
- 상위 방법을 통해 연결 후 SampleBroadcastReceiver를 클릭  
![image](https://github.com/synrtk/SynRTK/assets/149472847/5b8c84b3-8d5d-46cb-b64a-6ac1ad301b15)
- 연결상태, 시각, 위경도, FixMode, NMEA 데이터 등을 한눈에 확인 할 수 있음  
![image](https://github.com/synrtk/SynRTK/assets/149472847/10b9162c-2c49-49ff-961e-4d325c2ef2c0)








