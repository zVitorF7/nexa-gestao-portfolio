# Da planilha à operação compartilhada

## Contexto

Uma operação de cobrança recorrente precisa saber quem pagou, o que está em atraso e quanto foi entregue por cada cobrador. Quando os controles ficam em planilhas, cruzar essas informações e conferir as listas de rua pode exigir trabalho manual.

O Nexa Gestão foi desenvolvido para concentrar a conferência e a gestão financeira sem exigir que os cobradores abandonassem o papel. O primeiro desenho era local; a necessidade de acesso por mais de um funcionário levou à arquitetura online.

## Decisões técnicas

**Base central.** A aplicação utiliza SQLite em um servidor único. O navegador é a interface, e as operações financeiras passam pelo backend. A opção reduz a complexidade operacional para uma equipe pequena, mas mantém a dependência de conexão e do servidor.

**Sincronização incremental.** Após o carregamento inicial, os clientes consultam alterações a partir de um cursor. O backend retorna apenas os registros alterados quando possível. Revisões e transações ajudam a evitar que duas operações concorrentes sobrescrevam informações.

**Preservação do histórico.** Corrigir um recebimento não significa apagar o lançamento anterior. Estornos e novas baixas mantêm a sequência financeira. A data de recebimento e a competência são tratadas separadamente nos relatórios.

**Migração controlada.** O modelo XLSX recebe planos, cobradores, clientes e históricos. A prévia permite validar o arquivo antes de gravar; o commit confere novamente o conteúdo e a revisão. Dados desconhecidos permanecem sinalizados, em vez de virar pagamentos presumidos.

## Testes e limites

A candidata de 7/12/2026 registra 638 asserções aprovadas, além de cenários locais de carga com até 10 mil clientes e exportação concorrente. A navegação final em Chromium não foi concluída por restrição do ambiente de teste. Esses números descrevem a rodada de testes, não SLA ou capacidade garantida de produção.

## Próxima etapa

A versão 1.0.0 encontra-se em pré-entrega. A migração de dados reais, recuperação do backup externo e validação nos equipamentos do cliente são parte da implantação. O case será atualizado após o aceite, quando houver resultados reais de operação.
