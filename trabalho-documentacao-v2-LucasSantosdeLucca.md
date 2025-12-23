# Trabalho: Integração de Habilidades - 2025/2
## **Disciplina:** Redes de Computadores
### **Cursos:** Engenharia de Computação / Tecnologia em Análise e Desenvolvimento de Sistemas
**Nome:** Lucas Santos de Lucca  
**RA:** 2157217

---

## 📑 Tarefa 1: Tabela de Sub-Redes (0,5 Ponto)

| Sub-Rede | IPv4 - Sub-Rede | Máscara | IPv6 - Sub-Rede/Prefixo |
|:---|:---|:---|:---|
| **Pato Branco** | 200.136.17.0 | 255.255.255.192 (/26) | 2001:DB8:CAFE:1700::/64 |
| **Francisco Beltrão** | 200.136.17.64 | 255.255.255.224 (/27) | 2001:DB8:CAFE:1701::/64 |
| **Dois Vizinhos** | 200.136.17.96 | 255.255.255.224 (/27) | 2001:DB8:CAFE:1702::/64 |
| **Toledo** | 200.136.17.128 | 255.255.255.224 (/27) | 2001:DB8:CAFE:1703::/64 |
| **Medianeira** | 200.136.17.160 | 255.255.255.224 (/27) | 2001:DB8:CAFE:1704::/64 |
| **Santa Helena** | 200.136.17.192 | 255.255.255.224 (/27) | 2001:DB8:CAFE:1705::/64 |
| **pb-vit** | 200.136.17.224 | 255.255.255.252 (/30) | 2001:DB8:CAFE:17FF:0:0:0:0/112 |
| **vit-fb** | 200.136.17.228 | 255.255.255.252 (/30) | 2001:DB8:CAFE:17FF:0:0:0:4/112 |
| **fb-ita** | 200.136.17.232 | 255.255.255.252 (/30) | 2001:DB8:CAFE:17FF:0:0:0:8/112 |
| **ita-pb** | 200.136.17.236 | 255.255.255.252 (/30) | 2001:DB8:CAFE:17FF:0:0:0:C/112 |
| **ita-dv** | 200.136.17.240 | 255.255.255.252 (/30) | 2001:DB8:CAFE:17FF:0:0:0:10/112 |

---

## 🖥️ Tarefa 2: Endereçamento Lógico (0,5 Ponto)

### LANs

| Dispositivo | Interface | IPv4 | Máscara | Gateway | IPv6 (GUA) | IPv6 (LLA) | IPv6 Gateway |
|:---|:---|:---|:---|:---|:---|:---|:---|
| **Roteador Pato Branco (Fa0/0)** | LAN | 200.136.17.1 | /26 | — | 2001:DB8:CAFE:1700::1/64 | FE80::1 | — |
| **Switch Pato Branco** | SVI | 200.136.17.2 | /26 | 200.136.17.1 | 2001:DB8:CAFE:1700::2/64 | EUI-64 | FE80::1 |
| **SRV-PB-DNS-DHCP** | NIC | 200.136.17.3 | /26 | 200.136.17.1 | 2001:DB8:CAFE:1700::3/64 | EUI-64 | FE80::1 |
| **SRV-PB-WEB** | NIC | 200.136.17.4 | /26 | 200.136.17.1 | 2001:DB8:CAFE:1700::4/64 | EUI-64 | FE80::1 |
| **Roteador Francisco Beltrão (Fa0/0)** | LAN | 200.136.17.65 | /27 | — | 2001:DB8:CAFE:1701::1/64 | FE80::1 | — |
| **Switch Francisco Beltrão** | SVI | 200.136.17.66 | /27 | 200.136.17.65 | 2001:DB8:CAFE:1701::2/64 | EUI-64 | FE80::1 |
| **SRV-FB-DNS-DHCP** | NIC | 200.136.17.67 | /27 | 200.136.17.65 | 2001:DB8:CAFE:1701::3/64 | EUI-64 | FE80::1 |
| **SRV-FB-WEB** | NIC | 200.136.17.68 | /27 | 200.136.17.65 | 2001:DB8:CAFE:1701::4/64 | EUI-64 | FE80::1 |
| **Roteador Dois Vizinhos (Fa0/0)** | LAN | 200.136.17.97 | /27 | — | 2001:DB8:CAFE:1702::1/64 | FE80::1 | — |
| **Switch Dois Vizinhos** | SVI | 200.136.17.98 | /27 | 200.136.17.97 | 2001:DB8:CAFE:1702::2/64 | EUI-64 | FE80::1 |
| **SRV-DV-DNS-DHCP** | NIC | 200.136.17.99 | /27 | 200.136.17.97 | 2001:DB8:CAFE:1702::3/64 | EUI-64 | FE80::1 |
| **SRV-DV-WEB** | NIC | 200.136.17.100 | /27 | 200.136.17.97 | 2001:DB8:CAFE:1702::4/64 | EUI-64 | FE80::1 |

### WANs

| Enlace | Roteador A | IP A | Roteador B | IP B | Máscara | IPv6 Prefix |
|:---|:---|:---|:---|:---|:---|:---|
| **pb-vit** | PB (Se0/0/0) | 200.136.17.225 | VT (Se0/0/1) | 200.136.17.226 | /30 | 2001:DB8:CAFE:17FF::0/112 |
| **vit-fb** | VT (Se0/0/0) | 200.136.17.229 | FB (Se0/0/1) | 200.136.17.230 | /30 | 2001:DB8:CAFE:17FF::4/112 |
| **fb-ita** | FB (Se0/0/0) | 200.136.17.233 | ITA (Se0/0/1) | 200.136.17.234 | /30 | 2001:DB8:CAFE:17FF::8/112 |
| **ita-pb** | ITA (Se0/0/0) | 200.136.17.237 | PB (Se0/0/1) | 200.136.17.238 | /30 | 2001:DB8:CAFE:17FF::C/112 |
| **ita-dv** | ITA (Fa0/1) | 200.136.17.241 | DV (Fa0/1) | 200.136.17.242 | /30 | 2001:DB8:CAFE:17FF::10/112 |

---

## 🗺️ Tarefa 3: Roteamento Estático (0,5 Ponto)

### Fluxo Assimétrico
- **Ida:** PB ➔ VT ➔ FB  
- **Volta:** FB ➔ ITA ➔ PB

### Roteador Pato Branco
#### IPv4
| Rede Destino | Máscara | Próximo Salto | Interface |
|:---|:---|:---|:---|
| 200.136.17.64 | 255.255.255.224 | 200.136.17.226 | Se0/0/1 |
| 200.136.17.96 | 255.255.255.224 | 200.136.17.237 | Se0/0/0 |

#### IPv6
| Rede /Prefixo | Próximo Salto | Interface |
|:---|:---|:---|
| 2001:DB8:CAFE:1701::/64 | 2001:DB8:CAFE:17FF::2 | Se0/0/1 |
| 2001:DB8:CAFE:1702::/64 | 2001:DB8:CAFE:17FF::C | Se0/0/0 |

### Roteador Francisco Beltrão
#### IPv4
| Rede Destino | Máscara | Próximo Salto | Interface |
|:---|:---|:---|:---|
| 200.136.17.0 | 255.255.255.192 | 200.136.17.233 | Se0/0/0 |
| 200.136.17.96 | 255.255.255.224 | 200.136.17.233 | Se0/0/0 |

#### IPv6
| Rede /Prefixo | Próximo Salto | Interface |
|:---|:---|:---|
| 2001:DB8:CAFE:1700::/64 | 2001:DB8:CAFE:17FF::8 | Se0/0/0 |
| 2001:DB8:CAFE:1702::/64 | 2001:DB8:CAFE:17FF::8 | Se0/0/0 |

### Roteador Vitorino
#### IPv4
| Rede Destino | Máscara | Próximo Salto | Interface |
|:---|:---|:---|:---|
| 200.136.17.0 | 255.255.255.192 | 200.136.17.225 | Se0/0/0 |
| 200.136.17.64 | 255.255.255.224 | 200.136.17.230 | Se0/0/1 |

#### IPv6
| Rede /Prefixo | Próximo Salto | Interface |
|:---|:---|:---|
| 2001:DB8:CAFE:1700::/64 | 2001:DB8:CAFE:17FF::0 | Se0/0/0 |
| 2001:DB8:CAFE:1701::/64 | 2001:DB8:CAFE:17FF::4 | Se0/0/1 |

### Roteador Itapejara D’Oeste
#### IPv4
| Rede Destino | Máscara | Próximo Salto | Interface |
|:---|:---|:---|:---|
| 200.136.17.0 | 255.255.255.192 | 200.136.17.238 | Se0/0/0 |
| 200.136.17.64 | 255.255.255.224 | 200.136.17.238 | Se0/0/0 |

#### IPv6
| Rede /Prefixo | Próximo Salto | Interface |
|:---|:---|:---|
| 2001:DB8:CAFE:1700::/64 | 2001:DB8:CAFE:17FF::E | Se0/0/0 |
| 2001:DB8:CAFE:1701::/64 | 2001:DB8:CAFE:17FF::E | Se0/0/0 |

### Roteador Dois Vizinhos
#### IPv4
| Rede Destino | Máscara | Próximo Salto | Interface |
|:---|:---|:---|:---|
| 200.136.17.0 | 255.255.255.192 | 200.136.17.241 | Fa0/1 |
| 200.136.17.64 | 255.255.255.224 | 200.136.17.241 | Fa0/1 |

#### IPv6
| Rede /Prefixo | Próximo Salto | Interface |
|:---|:---|:---|
| 2001:DB8:CAFE:1700::/64 | 2001:DB8:CAFE:17FF::10 | Fa0/1 |
| 2001:DB8:CAFE:1701::/64 | 2001:DB8:CAFE:17FF::10 | Fa0/1 |

