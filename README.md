# Hasil Kriptanalisis Hill Cipher oleh Cyber Fox

Program ini berhasil melakukan Kriptanalisis Known-Plaintext Attack (KPA) untuk memecahkan sandi Hill Cipher yang digunakan pada dokumen Cyber Fox. Berikut adalah rincian langkah dan hasil yang diperoleh:

---

## 1. Inisialisasi dan Persiapan Data

-   **Plaintext Diketahui (Setelah Dibersihkan)**:
    ```
    HELLOCYBERFOXATTACKERHERE
    ```
    Frasa ini adalah "Hello Cyber Fox, attacker here!" yang telah dihilangkan spasi, tanda baca, dan diubah menjadi huruf kapital.

-   **Ukuran Blok (Matriks Kunci)**:
    Program mengasumsikan bahwa kunci enkripsi adalah matriks berukuran $3 \times 3$. Ini berarti teks diproses dalam blok-blok berisi 3 karakter.

---

## 2. Pembentukan Matriks Plaintext (P) dan Ciphertext (C)

Untuk menemukan kunci enkripsi, program memerlukan pasangan matriks plaintext ($P$) dan matriks ciphertext ($C$) yang bersesuaian. Hubungan antara keduanya adalah $C = P \cdot K_{\text{enc}} \pmod{26}$. Dengan ukuran blok $3 \times 3$, kita menggunakan $3 \times 3 = 9$ karakter pertama dari plaintext yang diketahui dan ciphertext yang bersesuaian.

-   **9 Karakter Plaintext Pertama**: `"HELLOCYBE"`
-   **9 Karakter Ciphertext Pertama**: `"CDECCZDKQ"` (diambil dari awal `CIPHERTEXT_FULL`)

Setelah dikonversi menjadi representasi numerik (A=0, B=1, ..., Z=25), matriks-matriks berikut dibentuk:

-   **Matriks Plaintext (P)**:
    ```
    P = HELLOCYBE =
    H E L  ->  [7  4  11]
    L O C  ->  [11 14  2 ]
    Y B E  ->  [24 1   4 ]
    ```
    Output program:
    ```
    Matriks Plaintext (P):
    ⎡7   4   11⎤
    ⎢          ⎥
    ⎢11  14  2 ⎥
    ⎢          ⎥
    ⎣24  1   4 ⎦
    ```

-   **Matriks Ciphertext (C) yang Sesuai**:
    ```
    C = CDECCZDKQ =
    C D E  ->  [2  3   4 ]
    C C Z  ->  [2  2   25]
    D K Q  ->  [3  10  16]
    ```
    Output program:
    ```
    Matriks Ciphertext (C) yang sesuai:
    ⎡2  3   4 ⎤
    ⎢         ⎥
    ⎢2  2   25⎥
    ⎢         ⎥
    ⎣3  10  16⎦
    ```

---

## 3. Menghitung Invers Matriks Plaintext ($P^{-1}$)

Langkah selanjutnya adalah menghitung $P^{-1}$ (invers dari matriks P) modulo 26. Ini diperlukan untuk mengisolasi matriks kunci enkripsi $K_{\text{enc}}$ menggunakan rumus $K_{\text{enc}} = P^{-1} \cdot C \pmod{26}$.

-   Hasil perhitungan $P^{-1}$ oleh program:
    ```
    Menghitung P_inv (mod 26)...
    P_inv (mod 26) berhasil dihitung:
    ⎡20  15  22⎤
    ⎢          ⎥
    ⎢14  6   17⎥
    ⎢          ⎥
    ⎣13  19  20⎦
    ```
    Ini berarti matriks invers dari P adalah:
    $P^{-1} = \begin{pmatrix} 20 & 15 & 22 \\ 14 & 6 & 17 \\ 13 & 19 & 20 \end{pmatrix} \pmod{26}$

---

## 4. Menghitung Kunci Enkripsi ($K_{\text{enc}}$)

Dengan $P^{-1}$ yang telah didapatkan, matriks kunci enkripsi $K_{\text{enc}}$ dihitung.

-   Hasil perhitungan $K_{\text{enc}}$ oleh program:
    ```
    Menghitung Kunci Enkripsi (K_enc = P_inv * C)...
    Kunci Enkripsi (K_enc):
    ⎡6   24  1 ⎤
    ⎢          ⎥
    ⎢13  16  10⎥
    ⎢          ⎥
    ⎣20  17  15⎦
    ```
    Matriks kunci enkripsi yang berhasil ditemukan adalah:
    $K_{\text{enc}} = \begin{pmatrix} 6 & 24 & 1 \\ 13 & 16 & 10 \\ 20 & 17 & 15 \end{pmatrix}$

---

## 5. Verifikasi Kunci Enkripsi ($K_{\text{enc}}$)

Untuk memastikan keakuratan kunci $K_{\text{enc}}$ yang ditemukan, program melakukan verifikasi menggunakan blok plaintext dan ciphertext berikutnya yang diketahui.

-   **Blok Plaintext untuk Verifikasi**: `"RFO"` (karakter ke-10, 11, 12 dari plaintext diketahui)
    -   Numerik: `[17, 5, 14]`
-   **Blok Ciphertext Aktual yang Sesuai**: `"FYR"` (karakter ke-10, 11, 12 dari ciphertext awal)
    -   Numerik: `[5, 24, 17]`
-   **Proses Verifikasi**:
    Program menghitung $P_{\text{verify}} \cdot K_{\text{enc}} \pmod{26}$:
    $[17, 5, 14] \cdot \begin{pmatrix} 6 & 24 & 1 \\ 13 & 16 & 10 \\ 20 & 17 & 15 \end{pmatrix} \pmod{26}$
    Hasil perhitungan ini adalah `[5, 24, 17]`, yang setara dengan `"FYR"`.

-   Output verifikasi dari program:
    ```
    Melakukan verifikasi kunci K_enc...
    Plaintext untuk verifikasi: RFO -> [17, 5, 14]
    Ciphertext aktual: FYR -> [5, 24, 17]
    Ciphertext terhitung (P_verify * K_enc): FYR -> [5, 24, 17]
    Verifikasi K_enc BERHASIL!
    ```
    Karena ciphertext hasil perhitungan cocok dengan ciphertext aktual, kunci $K_{\text{enc}}$ terkonfirmasi benar.

---

## 6. Menghitung Kunci Dekripsi ($K_{\text{dec}}$)

Kunci dekripsi $K_{\text{dec}}$ adalah invers dari kunci enkripsi $K_{\text{enc}}$, yaitu $K_{\text{dec}} = K_{\text{enc}}^{-1} \pmod{26}$.

-   Hasil perhitungan $K_{\text{dec}}$ oleh program:
    ```
    Menghitung Kunci Dekripsi (K_dec = K_enc_inv)...
    Kunci Dekripsi (K_dec):
    ⎡8   5   10⎤
    ⎢          ⎥
    ⎢21  8   21⎥
    ⎢          ⎥
    ⎣21  12  8 ⎦
    ```
    Matriks kunci dekripsi yang berhasil ditemukan adalah:
    $K_{\text{dec}} = \begin{pmatrix} 8 & 5 & 10 \\ 21 & 8 & 21 \\ 21 & 12 & 8 \end{pmatrix}$

---

## 7. Mendekripsi Keseluruhan Pesan

Menggunakan kunci dekripsi $K_{\text{dec}}$, seluruh ciphertext yang panjang kini dapat didekripsi. Setiap blok ciphertext $C_{\text{blok}}$ dikalikan dengan $K_{\text{dec}}$ untuk mendapatkan blok plaintext $P_{\text{blok}}$.

-   Output program yang menampilkan kunci dan awal pesan yang didekripsi:
    ```
    --- HASIL KRIPTANALISIS ---

    Kunci Enkripsi (K_enc) yang ditemukan:
    ⎡6   24  1 ⎤
    ⎢          ⎥
    ⎢13  16  10⎥
    ⎢          ⎥
    ⎣20  17  15⎦

    Kunci Dekripsi (K_dec) yang ditemukan:
    ⎡8   5   10⎤
    ⎢          ⎥
    ⎢21  8   21⎥
    ⎢          ⎥
    ⎣21  12  8 ⎦

    Pesan yang berhasil didekripsi (awal pesan):
    HELLOCYBERFOXATTACKERHERECRYPTOGRAPHYISCRUCIALFORSAFEGUARDINGINFORMATIONINCOMPUTINGSYSTEMSANDPLAYSANINTEGRALROLEINTHEDAILYLIVESOFBILLIONSOFPEOPLEWORLDWIDEBYENSURINGTHESECURITYOFBOTHSTOREDANDTRANSMITTE...
    ```

-   **Pesan yang Didekripsi**:
    Bagian awal dari pesan yang berhasil didekripsi adalah:
    `HELLOCYBERFOXATTACKERHERE`
    Ini cocok persis dengan plaintext yang diketahui, yang merupakan indikasi kuat keberhasilan proses kriptanalisis.
    Kelanjutan pesan:
    `HELLOCYBERFOXATTACKERHERECRYPTOGRAPHYISCRUCIALFORSAFEGUARDINGINFORMATIONINCOMPUTINGSYSTEMSANDPLAYSANINTEGRALROLEINTHEDAILYLIVESOFBILLIONSOFPEOPLEWORLDWIDEBYENSURINGTHESECURITYOFBOTHSTOREDANDTRANSMITTEDDATAASACORECOMPONENTOFMANYSECURITYPROTOCOLSPARTICULARLYTRANSPORTLAYERSECURITYTLSCRYPTOGRAPHICMETHODSPROVIDESTRONGENCRYPTIONACROSSVARIOUSAPPLICATIONSHOWEVERDESPITEITSSIGNIFICANCECRYPTOGRAPHYREMAINSVULNERABLEITSSECURITYCANBEENTIRELYCOMPROMISEDBYASINGLEDESIGNFLAWORCODINGERRORTRADITIONALSOFTWARETESTINGTECHNIQUESSUCHASUNITTESTINGAREINADEQUATEFORIDENTIFYINGCRYPTOGRAPHICWEAKNESSESINSTEADCRYPTOGRAPHICSECURITYISREINFORCEDTHROUGHRIGOROUSMATHEMATICALPROOFSANDFORMALANALYSISTOVERIFYADHERENCETOCRITICALSECURITYPRINCIPLESOFTENBASEDONREASONABLEASSUMPTIONSONEOFTHEEARLYENCRYPTIONTECHNIQUESTHATADVANCEDBEYONDSIMPLESUBSTITUTIONCIPHERSISTHEHILLCIPHERDEVELOPEDINTHETHCENTURYUNLIKEMONOALPHABETICCIPHERSTHEHILLCIPHERUSESLINEARALGEBRAANDMATRIXMULTIPLICATIONTOENCRYPTBLOCKSOFLETTERSSIMULTANEOUSLYMAKINGITMORERESISTANTTOFREQUENCYANALYSISHOWEVERDESPITEITSMATHEMATICALSOPHISTICATIONITCANBEDECRYPTEDIFANATTACKEROBTAINSENOUGHPLAINTEXTCIPHERTEXTPAIRSALLOWINGTHEMTOSOLVEFORTHEENCRYPTIONMATRIXTHISHIGHLIGHTSAFUNDAMENTALPRINCIPLEINMODERNCRYPTOGRAPHYTRUESECURITYRELIESNOTJUSTONSECRECYBUTALSOONSOLIDMATHEMATICALFOUNDATIONSANDCOMPUTATIONALINFEASIBILITYAA`
    Pesan ini tampaknya merupakan teks yang koheren dan bermakna, membahas tentang pentingnya kriptografi.

---

## Kesimpulan

Kriptanalisis Known-Plaintext Attack (KPA) berhasil diterapkan. Program berhasil:
1.  Mengidentifikasi matriks plaintext ($P$) dan ciphertext ($C$) yang bersesuaian dari data yang diketahui.
2.  Menghitung invers matriks plaintext ($P^{-1}$).
3.  Menemukan matriks kunci enkripsi ($K_{\text{enc}}$).
4.  Memverifikasi keakuratan $K_{\text{enc}}$.
5.  Menghitung matriks kunci dekripsi ($K_{\text{dec}}$).
6.  Menggunakan $K_{\text{dec}}$ untuk mendekripsi seluruh pesan ciphertext yang diberikan, mengungkap isi asli dokumen.

Cyber Fox telah berhasil membongkar pesan ini!
