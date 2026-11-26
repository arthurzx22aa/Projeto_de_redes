# Projeto_e_redes
Projeto da disciplina CIN154 Redes de Computadores do CIn-UFPE.

# Serviço de Nomes com Calculadora (UDP e TCP)

Projeto de redes que implementa um servidor de nomes UDP e dois serviços de calculadora (um via UDP e outro via TCP). Os clientes consultam o servidor de nomes para descobrir o endereço do serviço e depois enviam a requisição de cálculo.

## Componentes

- `name_server.py`: servidor de nomes (UDP, porta 60000). Aceita `GET <servico>` e `REGISTER <servico> <ip> <porta>`.
- `udp_server.py`: calculadora via UDP (porta 60001).
- `tcp_server.py`: calculadora via TCP (porta 60002).
- `udp_client.py`: cliente que consulta o servidor de nomes e usa a calculadora UDP.
- `tcp_client.py`: cliente que consulta o servidor de nomes e usa a calculadora TCP.
- `inexistent_client.py`: cliente que consulta um serviço inexistente para testar o erro.

## Como executar

Basta rodar:

```
make
```

## Protocolo

- Servidor de nomes: `GET calculator_udp` retorna `FOUND <ip> <porta>`.
- Calculadora: `CALC <num1> <operador> <num2>` retorna `RESULT <valor>`.
- Erros retornam mensagens como `erro servico nao encontrado` ou `erro no formato`.
