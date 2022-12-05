Brugere med rollen “Brugeradministrator” kan logge ind som andre brugere, fx for at se hvordan et dokument vises for en given bruger.

På brugerlisten (`/admin/people`) fremsøges den bruger man vil logge ind som og så vælges “Masquerade as”:

<img width="1792" alt="Screenshot 2022-12-05 at 14 06 51" src="https://user-images.githubusercontent.com/11267554/205646098-00a32165-315f-401f-9f21-f8f8bf1e6152.png">

og man bliver logget ind som den valgte bruger:

<img width="1792" alt="Screenshot 2022-12-05 at 14 15 45" src="https://user-images.githubusercontent.com/11267554/205646482-add9f8f8-1c76-4866-af29-c5c0c49d92ff.png">

For at afslutte maskeraden tilgås `/unmask`, dvs. fx <https://emnemodul.sundhedogomsorg.dk/unmask>, <https://loop.sundhedogomsorg.dk/unmask> eller <https://risikataloop.sundhedogomsorg.dk/unmask>.

# Tildeling af brugerroller

Brugerroller tildeles via “[BAM](http://bam/)” af den lokale BAM-administrator. Rollen “Brugeradministrator” i Loop hedder “ GG-Rolle-B2C-Loop-UserAdministrator-Prod” i BAM.