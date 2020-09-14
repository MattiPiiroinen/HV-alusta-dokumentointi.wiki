# ASENNUKSET:
-Luotiin uudet virtuaali koneet WMWarella. (Microsoft server 2016)
-Ennen asennus median valitsemista vaihdettiin VM:en valikosta UEFI Biossiksi **VM -> Settings -> Options -välilehti -> Advanced -> firmware UEFI to Bios**

- Asennettiin koneisiin windows server 2019 medialla SW_DVD9_Win_Server_STD_CORE_2019_1809.5_64Bit_English_DC_STD_MLF_X22-34333.iso
- HV01 = Desktop experience
- HV02 = Core versio
- Molempien koneitten pääkäyttö salasanaksi asetettiin: Q2werty

## HV01
- Asennettiin Virtual ware tools
- Vaihdettiin koneen Nimi uusi nimi **HV01** 
- **Vaihdettiin verkko-osoitteet seuraaviksi:**
* IP: 192.168.196.10
*   Subnet mask: 255.255.255.0
*   Default gateway: 192.168.196.2
*   DNS: 127.0.0.1

- Asennettin Activy Directory Domains services
- Lisättiin uusi forest firma.intra (salasana: Q2werty)
- Korotettiin palvelin AD:n pääkoneeksi
- Tarkistettiin ja asennettiin päivitykset
- Laitettiin IE enchanced security Configuration pois päältä

## HV02
- Asennettiin VM tools. (D:/setup.exe)
- Ajettiin komento `sconfig cmd`
* **Vaihdettiin verkko asetukset ja nimi seuraavaksi:**
*   Nimi: HV02
*   IP: 192.168.196.20
*   Subnet mask: 255.255.255.0
*   Default gateway: 192.168.196.2
*   DNS: 192.168.196.10
- Liitettiin kone domainiin firma.intra
- Tarkistettiin päivitykset ja asennettiin ne


 







