  Logrotate 
`/sbin` klasörünün altında ter alan bir linux komutudur.Log dosyalarını günlük, haftalık,aylık ve yıllık olarak parçalar,sıkıştırır ve belirli aralıklarla siler.
`/etc` dizinin altında `logrotate.conf` isimi  konfigürasyon  dosyasında wtmp ve utmp loglar ı için genel ayarlar mevcuttur.Dosya değişmediği sürece belirtilen parametrelerle rotate işlemi gerçekleşir.
### Mongodb log dosyası için logrotate kullanımı
`/etc/logrotate.d` dizininde mongo için düzenlenmiş konfigurasyon dosyası yoksa `touch mongodb` ile bir dosya oluşturmalıyız.`vim mongodb` ile içine gerekli parametreleri yazıyoruz.
>  /var/log/mondodb/mongodb.log {

>daily 

>missingok

>rotate 7

>compress

>delaycompress

>datext

>copytruncate

>}

Mongodb.log dosyasını tek bir dosya olarak degil günlük dosyalar şeklinde parçalanarak saklancak.Bir gün önceki log dosyası sıkıştırılcak.Sistemde rotate 7 olduğu  için son yedi günün log dosyaları saklanacak.Bu nedenle hergün sırayla 7 sayısını korumak için loglar silinerek güncellenecek.

