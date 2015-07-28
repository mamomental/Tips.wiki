cmd 에서
netsh wlan show drive
를 입력했을 때
호스트된 네트워크 지원 : 예

라고 되어야 함
netsh wlan set hostednetwork mode=allow ssid=[wifi name] key=[password]

netsh wlan start hostednetwork 

어뎁터 설정 변경 > 이더넷 > 속성

체크 : 다른 네트워크~ 
홈 네트워크 