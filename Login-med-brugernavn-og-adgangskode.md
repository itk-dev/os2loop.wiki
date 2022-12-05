En bruger med rollen “Brugeradministrator” kan oprette brugere der kan logge ind med brugernavn og adgangskode (i stedet for via “Medarbejderlogin”).

En bruger der skal kunne logge ind med brugernavn og adgangskode oprettes på følgende vis:

1. Opret ny bruger via brugerlisten (`/admin/people` > “Tilføj bruger” (`/admin/people/create`))
2. Udfyld e-mail for brugeren (brugeren modtager login-url på mail)
3. Giv brugeren rollen “Login med brugernavn og adgangskode”
4. Markér “Påmind bruger om ny konto”
5. Gem brugeren (tryk “Opret konto”)

Brugeren modtager nu en e-mail med en engangs-login-url og kan via denne sætte en adgangskode.

Hvis “Show Drupal login” er markeret på `/admin/config/os2loop/os2loop_user_login/settings` skal brugeren efterfølgende gå til `/user/login` for at logge ind og ellers til `/user/login#drupal-login`.