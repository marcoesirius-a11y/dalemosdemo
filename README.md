# Dalem OS Saúde

**A clínica organizada, para o profissional cuidar do paciente e não da papelada.**

Projeto do **Hack Brasil 2026**, trilha **Saúde & bem-estar**.

- **Demonstração ao vivo:** https://marcoesirius-a11y.github.io/dalemosdemo/app.html
- **Página do projeto:** https://marcoesirius-a11y.github.io/dalemosdemo/

> A demonstração usa **apenas dados sintéticos**, gerados no próprio código. Nenhum dado real de paciente é usado, coletado ou enviado a servidor algum.

## O problema

Clínicas e consultórios pequenos e médios no Brasil tocam o dia a dia com agenda em caderno ou planilha, WhatsApp pessoal, maquininha, pasta de convênios e receita em papel. As consequências aparecem para todos:

- **Horários perdidos:** paciente falta sem ter sido confirmado, e quem queria aquele horário nunca é chamado.
- **Dinheiro que escapa:** consulta feita e não cobrada, taxa da maquininha ignorada, repasse do profissional calculado à mão.
- **Paciente esquecido:** quem precisava de retorno some, a reclamação vira nota pública, o atestado sai sem CNPJ ou sem o registro do profissional.
- **Risco com a LGPD:** dado de saúde é dado sensível, e a maioria dos consultórios não tem trilha de auditoria nem como atender o pedido do titular.

## A solução

O Dalem OS Saúde junta o fluxo inteiro num só sistema, em que cada etapa alimenta a próxima:

**agendar → confirmar → chegar → atender → documentar → cobrar → pedir avaliação → trazer de volta**

| Módulo | O que faz |
|---|---|
| Painel | Mostra o que precisa de atenção hoje e o que falta configurar, em linguagem simples. |
| Agenda | Confirmação, lembrete pronto para WhatsApp, chegada, falta, cancelamento e **fila de espera**: ao cancelar, o sistema sugere quem encaixar. |
| Pacientes e prontuário | Ficha com histórico por profissional, alergias em destaque e documentos gerados. |
| Atendimento | Registro feito pelo profissional e geração de **receita, atestado e pedido de exame** impressos com cabeçalho da clínica e registro (CRM/CRP). |
| Financeiro | Atendimento finalizado vira cobrança. Pix, cartão, dinheiro e convênio; **líquido com a taxa da maquininha**; **repasse por profissional**; exportação CSV para o contador. |
| Caixa do dia | Abertura, sangria e fechamento conferindo a gaveta. |
| Convênios | Pedidos de autorização com código, validade e anexo. |
| Relatórios | Faturamento, variação, ticket médio, taxa de faltas, inadimplência e formas de pagamento. |
| Reputação | Convite de avaliação após bom atendimento, insatisfeito tratado em particular, resposta sugerida para o gestor revisar. |
| Trazer de volta | Pacientes sem retorno há mais de 3 semanas e aniversariantes, com mensagem pronta. |
| Segurança e LGPD | Trilha de auditoria ao vivo, **exportar e eliminar dados do titular** (art. 18) mantendo prontuário e registros fiscais. |

### Limites éticos

O Dalem OS **não diagnostica nem prescreve**. Todo conteúdo clínico é escrito e decidido pelo profissional de saúde; o sistema organiza, imprime e registra.

## Benefícios

**Para o profissional e a clínica:** menos tempo administrativo, menos faltas, nenhuma consulta sem cobrança, fechamento de mês sem planilha, documentos completos e indicadores sem montar relatório.

**Para o paciente:** lembrete e confirmação pelo WhatsApp, menos espera, atendimento com histórico e alergias à vista, documentos válidos, dados protegidos e um canal para ser ouvido quando algo dá errado.

## Como executar

O projeto é uma aplicação web estática, sem build e sem dependências para instalar.

```bash
git clone https://github.com/marcoesirius-a11y/dalemosdemo.git
cd dalemosdemo
python3 -m http.server 8000
# abra http://localhost:8000/app.html
```

Ou abra `app.html` direto no navegador. O botão **"Recomeçar a demo"** gera os dados fictícios de novo.

### Roteiro rápido para testar

1. **Agenda:** confirme um paciente "Aguardando confirmação", marque "Chegou" e clique em **Atender**.
2. **Atendimento:** escreva o registro, marque Receita e Atestado e finalize. Os documentos aparecem prontos para imprimir.
3. **Financeiro:** a cobrança já está lá. Clique em **Receber** e veja o líquido e o repasse mudarem.
4. **Agenda:** cancele um horário e veja a sugestão de encaixe da fila de espera.
5. **Pacientes:** abra uma ficha e teste **Exportar dados (LGPD)** e **Eliminar dados pessoais**.
6. **Segurança e LGPD:** cada ação acima aparece na trilha de auditoria.

## Arquitetura

- `index.html`: página pública do projeto.
- `app.html`: aplicação de página única em HTML, CSS e JavaScript puro.
  - `gerarDados()` cria clínica, profissionais, pacientes, agenda de 5 semanas, cobranças, autorizações e avaliações **sintéticas** a partir de uma semente fixa.
  - Estado único `S`, salvo no `localStorage` do navegador (com tratamento de erro); nada sai do navegador.
  - Cada tela é uma função `vNome()` que devolve HTML; `render()` redesenha a tela atual.
  - Toda ação relevante chama `audit()`, que alimenta a trilha de auditoria.
- Hospedagem: GitHub Pages (HTTPS).

## Próximos passos

Backend com isolamento por clínica no banco, autenticação com permissões por função, envio real de lembretes pelo WhatsApp e portal do paciente para confirmar e baixar documentos.

## Licença

MIT. Veja `LICENSE`.
