SYN-RTK (Synerex-RTK)
# 1. App 실행
![image](https://github.com/synrtk/SynRTK/assets/149472847/614deb83-0876-4668-a601-99698647bc4a)  
실행 후 권한 요청들에 대해 모두 허용  

![image](https://github.com/synrtk/SynRTK/assets/149472847/b6f64ca4-8273-4d2e-8d1a-59c3391174c5)|![image](https://github.com/synrtk/SynRTK/assets/149472847/0f4115b0-88f8-446f-8f0a-da95b43fd6a8)|![image](https://github.com/synrtk/SynRTK/assets/149472847/69acbbca-cf55-4a73-9125-571b11476281)|
---|---|---|

# 2. 옵션 설정  
## 2.1 Home 화면 - 옵션 설정
![image](https://github.com/synrtk/SynRTK/assets/149472847/ef8655cf-ae60-4b71-a306-e3eba93ef973)

|옵션|값|설명|
|------|---|---|
|Status|ON/OFF|USB 또는 Bluetooth, NTRIP 서버와 연결 상태 브로드캐스팅|
|Position|ON/OFF|위성 신호를 수신하여 획득한 위치 정보 브로드캐스팅|
|NMEA|ON/OFF|위성 신호 NMEA 데이터 브로드캐스팅|
|Connect at running SynRTK|ON/OFF| 앱 실행 시, 기존 연결 정보로 연결|
|Connect at plugging USB in|ON/OFF| USB 꽂으면, 장치에 연결 |
|Move back|ON/OFF|NTRIP까지 연결되면, Back으로 SynRTK 앱을 감춤|
|Position Log|텍스트|위치 정보 로그|
|NMEA Log|텍스트|NMEA 데이터 로그|

## 2.1.1 NTRIP 서버 설정
### SynRTK 단말에 내장된 NTRIP Account 사용하거나 외부 NTRIP Account 사용

![image](https://github.com/synrtk/SynRTK/assets/149472847/043ef82f-a79c-4c77-bad1-b36c2da87000)|![image](https://github.com/synrtk/SynRTK/assets/149472847/baa21ae1-bd4d-49e9-9cd3-81eb3f165da9)|![image](https://github.com/synrtk/SynRTK/assets/149472847/ad0a9724-20c4-4f9b-9362-1452a023a92d)
---|---|---|

## 2.2 Satellite 화면 - 위성 신호 세기 / 위치 표시
![image](https://github.com/synrtk/SynRTK/assets/149472847/c67f68fb-1603-4de8-ada0-5212f935da5a)

|필드|설명|
|------|---|
|S. Used|사용되는 위성의 수|
|PDOP|Position dilution of precision|
|HDOP|Horizontal dilution of precision|
|VDOP|Vertical dilution of precision|

|DOP value|설명|
|------|---|
|<1|Ideal|
|1-2|Excellent|
|2-5|Good|
|5-10|Moderate|
|10-20|Fair|
|>20|Poor|

참고 https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))


# 3. SynRTK 단말 연결
## 3.1 USB로 연결 (선택1) 
USB로 테블릿과 SYN-RTK 단말 연결 (USB-C to USB-C)  

### 3.1.1  연결 시 권한 요청에 대해 "허용" 선택하고, 항상 허용에 체크하지 않음

![image](https://github.com/synrtk/SynRTK/assets/149472847/4b917de1-c699-40bc-9fb1-b5e7c6d5e520)


### 3.1.2 USB 클릭 -> Connect 버튼 -> Connected 확인
연결이 완료되면 상단 USB 표식이 녹색으로 바뀜  
데이터가 수신되면 청색 깜빡임

![3 1 2](https://github.com/synrtk/SynRTK/assets/149472847/0e6b0370-2583-4814-b4dd-7b4fd4f7a128)|![image](https://github.com/synrtk/SynRTK/assets/149472847/2dd6369e-58ba-428a-99ff-151c43ce97b9)|![image](https://github.com/synrtk/SynRTK/assets/149472847/57647ce5-2d7a-4cc8-b440-5e94dd5a4743)|  
---|---|---|

## 3.2 Bluetooth로 연결 (선택2)
Bluetooth로 태블릿과 SYN-RTK 단말 연결  

### 3.2.1 SynRTK 단말 블루투스 페어링
최초 연결 시 먼저 테블릿에 SynRTK 단말을 페어링시킴  
Bluetooth 클릭 후 Bluetooth 설정의 Open 클릭하여 진행 (또는 직접 안드로이드 단말의 블루투스 설정에서 페어링 진행)  

![image](https://github.com/synrtk/SynRTK/assets/149472847/7541d4b0-8ace-4304-973f-f0e6638805fa)|![image](https://github.com/synrtk/SynRTK/assets/149472847/ea33fa93-d82f-4de7-b94a-42284618c3fe)|![image](https://github.com/synrtk/SynRTK/assets/149472847/c3f965d3-97f9-47d9-bc2d-c1bc7f716663)|
---|---|---|

### 3.2.2 Bluetooth 클릭 -> Connect 버튼 -> Connected 확인  
연결이 완료되면 상단 Bluetooth 표식이 녹색으로 바뀜  
데이터가 수신되면 청색 깜빡임

![image](https://github.com/synrtk/SynRTK/assets/149472847/b8ceb7ad-d8f6-4b2c-ae10-ffae866f51a4)|![image](https://github.com/synrtk/SynRTK/assets/149472847/88245b94-6ea1-45cf-9b0c-9094f17b437b)|
---|---|
