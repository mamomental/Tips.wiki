# 하드디스크 추가

sudo fdisk -l
---
   현재 시스템의 디스크 파티션 정보 확인   

sudo fdisk /dev/sdb
---
   _partition 생성할 HDD 선택_   
1. command : n(partition 생성)   
2. command : p(partition 타입 결정 : primary)   
3. partition number: default   
4. first sector : default   
5. Last sector : default   
6. command : w(저장)

sudo mkfs.ext4 /dev/sdb
---
   ext4 파일시스템으로 포맷   
   ntfs 파일시스템도 인식은 가능하나 읽기 전용이라고 함   

sudo mkdir /SAMBA/HDD2T_1
---
sudo vi /etc/fstab
---
   tip : NAS용도로 사용하기 위해 삼바설정한 디렉토리 하위에 마운트를 시킨다.(삼바쪽 설정을 더이상 건드리지 않아도 된다)   
   /dev/sdb   /HDD2T_1/HDD2T_1  ext4    defaults    0   1   

sudo mount -a
---

ext4 reserved space 줄이기
---
   sudo tune2fs -l /dev/sdb | grep 'Reserved block count'   
   sudo tune2fs -m 0 /dev/sdb