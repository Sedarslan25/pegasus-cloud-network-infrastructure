# Pegasus · Ağ Altyapısı Simülasyonu

**Cisco Packet Tracer üzerinde iki yerel ağı WAN omurgası ve OSPF yönlendirmesiyle birbirine bağlayan eğitim senaryosu.**

Ayrı yerel ağlardaki iki uç cihazın haberleşebilmesi için yönlendiricilerin uzak ağlara nasıl ulaşacağını bilmesi gerekir. Bu laboratuvar, rotaların OSPF ile paylaşılmasını gösterir.

![Ağ topolojisi ve bağlantı kontrolleri](docs/topoloji.png)

## Örnek kullanım

İki yerel ağın yönlendirme tablolarını karşılaştırın. Simülasyon içinde bir uçtan diğerine ping gönderip paketin izlediği yolu inceleyin. Proje akademik bir senaryodur ve şirketin gerçek altyapısını temsil etmez.

## Çalıştırma

Cisco Packet Tracer ile `Pegasus_Network_Projesi.pkt` dosyasını açın. Rapor ve ekran görüntülerine [docs](docs/) klasöründen ulaşabilirsiniz.

<details>
<summary>Teknik ayrıntılar ve kurulum notları</summary>

## Architecture

- Two LAN segments: `192.168.1.0/24` and `192.168.2.0/24`
- `10.0.0.0/24` WAN backbone
- OSPF dynamic routing in Area 0
- Cisco 2911 routers and Packet Tracer topology
- Virtualized Windows Server and client scenario
- Central Web, Mail, and DNS services with a PaaS-oriented design

## Contents

- `Pegasus_Network_Projesi.pkt` — runnable Cisco Packet Tracer topology
- `docs/` — technical design, system-analysis, configuration, and authentic system screenshots

## Run

1. Install Cisco Packet Tracer.
2. Open `Pegasus_Network_Projesi.pkt`.
3. Inspect routing tables and verify inter-site connectivity with ping tests.

## Notes

This is an academic infrastructure simulation for a company scenario. It does not use, expose, or claim to represent a production environment of the named company.

## Tools

Cisco Packet Tracer, Oracle VM VirtualBox, OSPF, WAN routing, network services

</details>
