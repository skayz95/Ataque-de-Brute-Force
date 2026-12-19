# Ataque-de-Brute-Force
Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux
Para simular ataques de força bruta com segurança (como testes em SSH, FTP ou aplicações web locais), o ideal é isolar o Metasploitable 2 em uma rede Host-Only Adapter (rede exclusiva entre host e VMs, sem exposição à rede doméstica ou à internet), mantendo o Kali Linux com acesso à rede apenas quando precisar baixar pacotes ou wordlists.
Links oficiais para download Oracle VirtualBox <https://www.virtualbox.org/wiki/Downloads>   Kali Linux <https://www.kali.org/get-kali/#kali-platforms>   Metasploitable 2 <https://docs.rapid7.com/metasploit/metasploitable-2/>

Passo a passo de configuração
1.Criar e conferir a rede Host-Only no VirtualBox:Ferramentas.Rede">Abra o VirtualBox, vá em Ferramentas (ou Tools) > Rede > Adaptadores de Rede Host-Only e crie/ative um adaptador (padrão comum: vboxnet0, sub-rede 192.168.56.0/24 com DHCP ativo ou IP estático configurado).Verification: O adaptador aparece listado com endereço IPv4 na faixa 192.168.56.x (ex.: 192.168.56.1).
2.Importar e isolar o Metasploitable 2:Apenas Host-Only.Extraia o arquivo ZIP do Metasploitable 2, crie uma VM Linux (ou importe o disco .vmdk existente) e, em Configurações > Rede, deixe apenas Adaptador 1 habilitado como Placa de Rede em Modo Host-Only apontando para o adaptador criado. Evite modo Bridge para não expor a máquina vulnerável à sua LAN.Verification: Na aba Rede da VM, não há segundo adaptador ativo nem encaminhamento de portas para a rede externa.
3.Configurar a rede do Kali Linux:Host-Only (e NAT opcional).Importe a imagem VM do Kali Linux no VirtualBox. Configure o Adaptador 1 como Placa de Rede em Modo Host-Only (mesmo vboxnet0 do alvo). Se precisar atualizar pacotes ou baixar wordlists, habilite um Adaptador 2 em NAT apenas durante o download e desative depois se quiser isolamento estrito.Verification: Ambas as VMs compartilham a mesma sub-rede Host-Only sem que o alvo tenha rota para a internet.
4.Iniciar as VMs e coletar os IPs:Console local.Ligue o Metasploitable 2 (credenciais padrão documentadas: msfadmin / msfadmin) e rode ip a ou ifconfig para anotar o IP (ex.: 192.168.56.101 ou 192.168.56.102). Ligue o Kali Linux, abra o terminal e confira o IP da interface Host-Only com ip a.Verification: Cada VM exibe um endereço válido dentro do mesmo bloco /24 do adaptador Host-Only.
OBS: Para fins de exemplificação, será definido o ip 192.168.56.101 para o Metasploitable e o ip 192.168.56.102 para o Kali Linux.

Procurando portas abertas
1.Com as duas máquinas virtuais rodando, o próximo passo é verificar quais portas estão abertas em nosso servidor alvo, utilizando o seguinte copmando no terminal do Kali: nmap -sV -p 21,22,80,445,139 192.168.56.101

<img width="1432" height="540" alt="image" src="https://github.com/user-attachments/assets/fbd74235-027c-42e7-8707-218bea6c9f40" />
