# Desafio: brute force de senhas com Medusa e Kali Linux

Laboratório de força bruta contra o Metasploitable 2, em rede isolada.

## Etapas executadas
1. Enumeração SMB com `enum4linux` e `nmblookup` para levantar usuários e shares.
2. Criação de wordlists (`users.txt`, `passwords.txt`) com nomes e senhas comuns do alvo.
3. Password spraying com `smbclient` para validar usuários sem travar conta.
4. Ataque de força bruta com `medusa` nos serviços FTP, SSH e SMB.
5. Registro de credenciais válidas encontradas e do tempo de execução.

## Comandos principais
```bash
enum4linux -a 10.0.2.15
medusa -h 10.0.2.15 -U users.txt -P passwords.txt -M smbnt -t 4 -f
```

## Conclusão
Senha fraca + serviço exposto derruba qualquer perímetro. Mitigação: política de senha, bloqueio por tentativa e MFA.
