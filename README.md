# Nexa Gestão

Sistema de gestão de assinaturas e cobranças recorrentes, desenvolvido para organizar uma operação que utiliza planilhas e listas físicas de cobrança.

O objetivo foi manter a rotina dos cobradores em papel e melhorar a conferência na matriz. A equipe gera listas por rota, identifica os clientes pelo QR Code e confirma os recebimentos no sistema. Os cadastros, as baixas e os relatórios ficam centralizados em uma base compartilhada.

## Funcionalidades

- Cadastro de clientes, planos e cobradores; controle de assinaturas ativas e canceladas.
- Mensalidades, atrasos, baixas individuais ou em lote e estornos com histórico.
- Impressão de recibos e listas por cobrador, com identificação por QR Code.
- Importação de planilhas com prévia de validação e exportação de relatórios XLSX e CSV.
- Acesso multiusuário, permissões, auditoria e rotina de backup.

## Arquitetura

Python, SQLite, HTML, CSS e JavaScript. A aplicação é publicada em containers Docker, com Caddy como proxy HTTPS. O acesso pode ser feito por navegador ou PWA instalada no computador.

```mermaid
flowchart LR
  A[Operadores] -->|HTTPS| B[Aplicação web]
  B --> C[Backend Python]
  C --> D[(SQLite)]
  C --> E[Relatórios e backups]
```

A persistência passou de uma operação local para uma base central. A sincronização utiliza revisões e deltas, evitando transferir o estado completo a cada alteração. As regras financeiras são verificadas no servidor; operações sensíveis preservam o histórico e exigem confirmação.

## Qualidade

Na rodada de pré-entrega, em 7 de dezembro de 2026, foram registradas 638 asserções aprovadas, além de quatro cenários de carga e exportação. Um dos cenários utilizou 10 mil clientes fictícios. Outro verificou a consistência de uma exportação de mais de 60 mil eventos enquanto uma baixa ocorria na base ativa.

Esses resultados são de ambiente de teste local. A validação visual final, os equipamentos do cliente e a integração de backup externo fazem parte do aceite da implantação.

## Status

Versão 1.0.0 em pré-entrega. Migração da base real e validação final de operação pendentes.

Este repositório apresenta o projeto e suas decisões técnicas. O código-fonte e os dados operacionais não são distribuídos aqui.

[Case técnico](case-tecnico.md)
