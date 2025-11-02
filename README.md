
# Teste de Força Bruta & Password Spraying — Lab (Kali / Metasploitable / DVWA)

## Resumo (Português)
Este projeto é um laboratório educacional que simula ataques de **força bruta** e **password spraying** usando **Kali Linux** e `medusa` contra ambientes vulneráveis (Metasploitable 2 + DVWA).
Montei duas VMs no **VirtualBox** em rede interna (host-only) e executei testes controlados em serviços como **FTP**, **formulários web** e **SMB** com wordlists pequenas.
O objetivo foi aprender o comportamento dessas técnicas, coletar evidências (logs, screenshots, pcap) e propor mitigações simples — por exemplo MFA, rate limiting e uso de protocolos seguros.
Todos os testes foram feitos somente em VMs do laboratório e com snapshots para restaurar o ambiente.

---

## Summary (English)
This is an educational lab simulating **brute-force** and **password spraying** attacks using **Kali Linux** and `medusa` against vulnerable targets (Metasploitable 2 + DVWA).
I set up two VMs in **VirtualBox** on an internal network (host-only) and ran controlled tests on services such as **FTP**, **web login forms**, and **SMB** using small wordlists.
The goal was to understand attack behavior, collect evidence (logs, screenshots, pcap) and recommend mitigations like MFA, rate limiting and secure protocols.
All tests were run only on my lab VMs with snapshots for safety.

---
