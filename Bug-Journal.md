* --> DissallowConcurrentExecution
* --> use new Guid for job ids
* --> preserve null or empty
* --> async await continue with
* --> Partition sayısı yetmiyor ve timeout alınıyor kafkadan bu nedenle retry a düşüyor ve tasklar birikmeye başlıyor.
birikmeye yol açan tasklar farklı bri status e alınır ve diğer bekleyen sağlıklı tasklar işlneir bu süre zarfında revize işlemleri başlatılır
* --> Work permit servis sayesinde bir taska sadece bir thread ve pod sahip olabiliyor
--> Worker service seçerek , gereksiz ip kullanmaya gerek yok, deployment da bir sıkıntı olur mu

Event-Tracking Api
GetReadyNextTask
AttempToRetryAfter -- After olması önemli yoksa sağlıklı taskları da bloklar
* -----Check these>>>>
* --> async/await 
* --> record c#
* --> func delegate
* --> Aggregate Root
