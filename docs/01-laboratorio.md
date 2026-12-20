# 01 — Preparacao do laboratorio

## VirtualBox
1. Desligue Kali e Metasploitable 2.
2. Em cada VM, abra **Configuracoes > Rede**.
3. Habilite o Adaptador 1 e escolha **Placa de Rede Exclusiva de Hospedeiro (Host-only Adapter)**.
4. Selecione o mesmo adaptador Host-only nas duas VMs.
5. Desative adaptadores Bridge e nao configure encaminhamento de portas.
6. Inicie as VMs.

Host-only permite comunicacao entre host e VMs sem conectar diretamente as VMs a rede fisica. Confira a faixa configurada em **Ferramentas > Rede > Redes somente do hospedeiro**. Se preferir Internal Network, o host nao tera acesso direto as VMs; registre essa escolha.

## Enderecos de exemplo
- Kali: `192.168.56.10/24`
- Metasploitable 2: `192.168.56.20/24`

Use esses enderecos apenas se forem compativeis com a faixa Host-only e estiverem livres. Nao configure gateway ou DNS para este laboratorio isolado.

No Kali (confirme o nome da interface com `ip -br link`):
```bash
sudo ip addr add 192.168.56.10/24 dev eth0
sudo ip link set eth0 up
ip -4 addr show eth0
```

No Metasploitable 2:
```bash
sudo ifconfig eth0 192.168.56.20 netmask 255.255.255.0 up
ifconfig eth0
```

As configuracoes podem ser temporarias e perdidas ao reiniciar.

## Conectividade
No Kali:
```bash
ping -c 4 192.168.56.20
```

Se falhar, confira adaptador, sub-rede, IP duplicado e estado da interface. Nao avance para os testes de autenticacao sem validar a conectividade.

## Registro
- Tipo de rede: [PREENCHER]
- Adaptador Host-only / nome da rede interna: [PREENCHER]
- IPv4 Kali: [PREENCHER]
- IPv4 Metasploitable 2: [PREENCHER]
- Resultado do ping: [PREENCHER]
- Evidencia: `evidencias/01-rede.png`
