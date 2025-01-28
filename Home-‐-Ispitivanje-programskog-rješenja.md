### 1. Test sustava: Prolaz Muzike

#### **Opis**  
Test provjerava neispravan tijek kroz aplikaciju prilikom odabira postavki za glazbu, pokušaj prolazka bez slušanja pjesme.

#### **Koraci ispitivanja:**
1. Otvoriti URL `/`.
2. Postaviti veličinu prozora na `1303x1100`.
3. Kliknuti na gumb **Zapocni**.
4. Kliknuti na gumb **Next**.
5. Prelaskom miša provjeriti interakciju s gumbom **Next**.
6. Unijeti dob: `34`.
7. Odabrati spol: **Muško**.
8. Kliknuti na gumb **Next**.
9. Odabrati emociju: **Sretno**.
10. Prilagoditi skalu osjećaja na vrijednost `4`.
11. Kliknuti na gumb **Next**.
12. Odabrati mirno stanje: **Calm**.

#### **Rezultat:**  
- Sustav uspješno prihvaća sve unose i prelazi na sljedeći korak.

![ProlazMuzike1](https://github.com/user-attachments/assets/084eb58a-8a4c-42f0-ac44-9561a5b5c849)

### 2. Test sustava: AdminLogin

#### **Opis**  
Test provjerava prijavu administratora u aplikaciju.

#### **Koraci ispitivanja:**
1. Otvoriti URL `/`.
2. Postaviti veličinu prozora na `1303x1100`.
3. Kliknuti na ikonu za administratora.
4. Unijeti korisničko ime: `admin`.
5. Unijeti lozinku: `password`.
6. Kliknuti na gumb **Prijava**.

#### **Rezultat:**  
- Sustav uspješno prijavljuje administratora.

![AdmniLogin2](https://github.com/user-attachments/assets/101c7972-f59c-4334-8059-4c2bfe8dd1ee)

### 3. Test sustava: Dodavanje pjesme (admin)

#### **Opis**  
Test provjerava funkcionalnost dodavanja nove pjesme putem administratorskog sučelja.

#### **Koraci ispitivanja:**
1. Otvoriti URL `/`.
2. Postaviti veličinu prozora na `1303x1100`.
3. Kliknuti na ikonu za administratora.
4. Unijeti korisničko ime: `admin`.
5. Unijeti lozinku: `password`.
6. Kliknuti na gumb **Prijava**.
7. Kliknuti na gumb **Korisnici**.
8. Unijeti podatke o pjesmi:
   - **Autor:** `Test`
   - **Naslov:** `Test`
   - **Žanr:** `Test`
   - **URL:** `https://moodtuneapp.onrender.com/admin/dodajPjesmu`
   - **Emocija:** `Tužna`
9. Kliknuti na gumb **Dodaj pjesmu**.

#### **Rezultat:**  
- Sustav uspješno dodaje pjesmu.

![DodavanjePjesmeAdmin3](https://github.com/user-attachments/assets/100e25a8-1087-4e2d-b367-044b6cdc79d0)

### 4. Test sustava: Brisanje pjesme (admin)

#### **Opis**  
Test provjerava funkcionalnost brisanja pjesme putem administratorskog sučelja.

#### **Koraci ispitivanja:**
1. Otvoriti URL `/`.
2. Postaviti veličinu prozora na `1303x1100`.
3. Kliknuti na ikonu za administratora.
4. Unijeti korisničko ime: `admin`.
5. Unijeti lozinku: `password`.
6. Kliknuti na gumb **Prijava**.
7. Kliknuti na gumb **Pjesme**.
8. Odabrati pjesmu iz kategorije **Tužne pjesme**.
9. Kliknuti na gumb za brisanje odabrane pjesme.

#### **Rezultat:**  
- Sustav uspješno briše pjesmu.

![AdminBrisanjePjsme4](https://github.com/user-attachments/assets/4a5dda15-a90b-4e21-b7ca-8bc56b0f70e9)

### 5. Test sustava: Prolaz ankete bez muzike

#### **Opis**
Test provjerava anketu bez odabira muzike, osiguravajući ispravan tijek kroz sustav.

#### **Koraci ispitivanja:**
1. Otvoriti URL `http://localhost:3000/`.
2. Postaviti veličinu prozora na `1710x947`.
3. Kliknuti na gumb **Zapocni**.
4. Kliknuti na gumb **Next**.
5. Prelaskom miša provjeriti interakciju s gumbom **Next**.
6. Napustiti gumb **Next** mišem.
7. Kliknuti na polje za unos **dob**.
8. Unijeti dob: `34`.
9. Kliknuti na opciju **Muško**.
10. Kliknuti na gumb **Next**.
11. Kliknuti na opciju **Calm**.
12. Povući i otpustiti klizač za osjećaje na vrijednost `4`.
13. Kliknuti na klizač.
14. Kliknuti na gumb **Next**.
15. Kliknuti na opciju **Motivated**.
16. Kliknuti na gumb **Next**.
17. Provjeriti interakciju s gumbom **Next** mišem.
18. Kliknuti na opciju **Sad**.
19. Povući i otpustiti klizač za osjećaje na vrijednost `4`.
20. Kliknuti na klizač.
21. Kliknuti na gumb **Next**.
22. Kliknuti na bijelu opciju (druga po redu).
23. Kliknuti na gumb **Next**.

#### **Rezultat**
- Sustav uspješno dovršava cijelu anketu bez odabira muzike.

![image](https://github.com/user-attachments/assets/89cf8bad-593d-4346-9be4-5baa57744bd2)


---

### Test sustava: Pokusaj prolaza do muzike bez odabira osjećaja

#### **Opis**
Test provjerava pokušaj prolaska kroz sustav do slušanja muzike bez odabira osjećaja.

#### **Koraci ispitivanja:**
1. Otvoriti URL `http://localhost:3000/`.
2. Postaviti veličinu prozora na `1710x947`.
3. Kliknuti na gumb **Zapocni**.
4. Kliknuti na gumb **Next**.
5. Prelaskom miša provjeriti interakciju s gumbom **Next**.
6. Napustiti gumb **Next** mišem.
7. Kliknuti na polje za unos **dob**.
8. Unijeti dob: `34`.
9. Kliknuti na opciju **Žensko**.
10. Kliknuti na gumb **Next**.
11. Provjeriti interakciju s gumbom **Next** mišem.
12. Kliknuti na gumb **Next**.
13. Kliknuti na sliku pozadine.
14. Dvaput kliknuti na sliku pozadine.
15. Kliknuti na sljedeći obrazac.

#### **Rezultat**
- Sustav uspješno prelazi korake bez odabira osjećaja do slušanja muzike.

![image](https://github.com/user-attachments/assets/dc830a1f-9829-41e7-93b7-8c2073804161)

### Test sustava: Prolazak kroz anketu 

#### **Opis**
Test provjerava tijek kroz anketu do odabira pjesme i slušanja muzike.

#### **Koraci ispitivanja:**
1. Otvoriti URL `http://localhost:3000/`.
2. Postaviti veličinu prozora na `1710x947`.
3. Kliknuti na gumb **Zapocni**.
4. Kliknuti na gumb **Next**.
5. Kliknuti na polje za unos **dob**.
6. Unijeti dob: `34`.
7. Kliknuti na opciju **Muško**.
8. Kliknuti na gumb **Next**.
9. Kliknuti na opciju **Calm**.
10. Postaviti klizač na vrijednost `4`.
11. Kliknuti na klizač.
12. Kliknuti na gumb **Next**.
13. Kliknuti na okvir s opcijama.
14. Kliknuti na opciju **Happy**.
15. Kliknuti na gumb za reprodukciju pjesme.
16. Kliknuti na gumb **Next**.

#### **Rezultat**
- Sustav omogućava slušanje pjesme nakon prolaska ankete.

![image](https://github.com/user-attachments/assets/b8662b43-de89-460d-b305-02a2e20dd036)




