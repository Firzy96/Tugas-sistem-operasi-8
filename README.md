# Tugas-sistem-operasi-8
1.Buatlah program myprog.sh yang memproses parameter $1, nilai parameter harus berupa string : 
start  stop   status   restart  reload   
Bila buka dari string tersebut, maka berikan pesan eror.  Sempurnakan program di bawah ini untuk keperluan tersebut   
#!/bin/sh   
See how we were called   case “$1” in   start)   
echo “Ini adalah start”   
;;   stop)   
echo “Ini adalah stop”   
;;   *)   
echo $”Usage:$0 {start|stop|restart|reload|status}” 
 ;; esac return
 <img width="1920" height="1080" alt="Screenshot (146)" src="https://github.com/user-attachments/assets/29cd00ff-4534-4cf7-8bc2-8cdc8422de00" />
 <img width="1920" height="1080" alt="Screenshot (147)" src="https://github.com/user-attachments/assets/79f0b0cc-e9e9-47b8-9fba-2d2b1ac34a5b" />
 <img width="1920" height="1080" alt="Screenshot (148)" src="https://github.com/user-attachments/assets/252c0ef0-eafd-4ba4-b138-6996327ed675" />

2.Buat sebuah fungsi pada script confirm.sh yang memberikan konfirmasi jawaban Yes, No atau Continue. Jika jawaban Yes, maka beri nilai balik 0, No = 1 dan Continue = 2 . Modifikasi kerangka program berikut untuk memenuhi permintaan tersebut.  
!/bin/sh   
 Confirm whether we really want to run this service confirm() {  local YES=”Y”    local NO=”N”    
local CONT=”C”   while :   
 do   
  	echo –n “(Y)es/(N)o/(C)ontinue? {Y] “   read answer   
answer=`echo “$answer” | tr ‘[a-z]’ ‘[A-Z]’` if [ 
$answer” = “” –0 “$answer” = $YES ]   then   
 	return 0 elif …. Then 
	 	return 2 
elif then 
	 	return 1 
fi 
 	done 
} 
Test fungsi diatas dengan program berikut : 
$nano testp.sh confirm.sh confirm   if [ $? –eq 0 ]  then   
echo “Jawaban YES OK” elif [ $? =eq 1 ]   then    echo “Jawaban NO” else 
 echo “Jawaban CONTINUE”  fi 
Perhatikan baris pertama, adalah loading dari fungsi confirm yang terdapat di script confirm.sh. Setelah eksekusi script tersebut, maka fungsi confirm dapat digunakan
<img width="1920" height="1080" alt="Screenshot (150)" src="https://github.com/user-attachments/assets/10cb4eaa-a682-40a2-8d2a-50374c736356" />
<img width="1920" height="1080" alt="Screenshot (150)" src="https://github.com/user-attachments/assets/c0b405bd-5ad9-44ae-801f-4247f04da59e" />
<img width="1920" height="1080" alt="Screenshot (151)" src="https://github.com/user-attachments/assets/4a18349f-107a-4154-a0f2-54872d45ec8c" />
<img width="1920" height="1080" alt="Screenshot (153)" src="https://github.com/user-attachments/assets/d303c9fb-fbd5-40ff-a20b-bc2fe796dc91" />
<img width="1920" height="1080" alt="Screenshot (154)" src="https://github.com/user-attachments/assets/c9b26d37-aeac-4d8d-92d6-84f2320e9480" />




