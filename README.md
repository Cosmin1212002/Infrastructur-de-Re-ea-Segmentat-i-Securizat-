# Infrastructura de Retea Segmentata si Securizata

## Despre Proiect
Acest proiect simulează o infrastructură de rețea pentru un sediu regional. Obiectivul principal este demonstrarea implementării conceptelor de Network Segmentation și Defense-in-Depth într-un mediu enterprise.
Proiectul a fost realizat în Cisco Packet Tracer și include configurații complete pentru Routere și Switch-uri Cisco.

## Arhitectură Tehnică
* Model: Router-on-a-Stick (802.1Q)
* Segmentare: 4 VLAN-uri active (Engineering, Admin, Guest, Management)
* Adresare: VLSM (192.168.10.0/24)
* Echipamente:
** Router Cisco 2911
** Switch Cisco 2960

## Tehnologii și Protocoale Implementate
* Layer 2 Security: Port Security cu Sticky MAC și limitarea numărului de adrese pe port pentru prevenirea atacurilor de tip MAC Spoofing.
* Layer 3 Security: Extended Access Control Lists (ACL) pentru izolarea traficului dintre rețeaua Guest și cea de Engineering.
* Servicii Rețea: DHCP Server configurat pe Router cu excluderea adreselor statice.
* Management: Acces securizat prin SSH v2 (Telnet dezactivat).
* VLAN Nativ: Schimbarea VLAN-ului nativ (99) pentru prevenirea atacurilor de tip VLAN Hopping.

## Teste:
* Verificare DHCP: Fiecare PC trebuie să primească un IP automat din pool-ul corespunzător VLAN-ului său.
* Test Izolare (ACL): Încercați un ping din VLAN-ul Guest către VLAN-ul Engineering. Rezultatul trebuie să fie Destination host unreachable.
* Test SSH: De pe Laptopul de Management, rulați ssh -l admin_airbus 192.168.10.194.
* Test Port Security: Conectați un dispozitiv nou la un port deja configurat; portul va trece automat în starea err-disabled.

## Cum se utilizează:
1. Descarcă fișierul `.pkt`.
2. Deschide-l în **Cisco Packet Tracer **.
3. Credențiale SSH: `Username: admin | Password: cisco`.

