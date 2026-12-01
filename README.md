# Medusa Brute-Force Lab

Laboratório prático de enumeração de rede e auditoria de autenticação (SMB / brute-force e password spraying) em ambiente virtualizado isolado para fins educacionais de cybersegurança.

## Ambiente e Ferramentas
* **Host / Gerenciamento:** Windows com Oracle VirtualBox
* **Máquina atacante:** Kali Linux
* **Alvo / Serviços testados:** Ambiente de laboratório ( Metasploitable2 )
* **Ferramentas utilizadas:** Nmap, enum4linux / smbclient, Medusa

## Arquivos do Laboratório
* `enum4_output.txt` — saída da enumeração de informações do serviço/rede.
* `smb_users.txt` — lista de usuários SMB identificados durante a enumeração.
* `users.txt` — wordlist de nomes de usuários utilizada nos testes.
* `pass.txt` — wordlist de senhas para testes de brute-force.
* `senhas_spray.txt` — lista de senhas selecionadas para testes de *password spraying*.

## Metodologia e Observações
1. Reconhecimento e enumeração inicial para levantar usuários e compartilhamentos disponíveis.
2. Organização das listas de usuários e senhas para os testes controlados.
3. Execução dos testes com Medusa e registro dos resultados nos arquivos `.txt`.

> **Aviso:** Todos os testes foram realizados exclusivamente em ambiente local controlado e isolado para aprendizado prático.