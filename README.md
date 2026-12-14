<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/traco-escuro.svg">
  <img src="assets/traco-claro.svg" width="100%" alt="Traço de OTDR da minha carreira: dados do ERP, atendimento, a rede, Performa e IA, seguindo para a próxima conexão.">
</picture>

Um OTDR manda um pulso de luz pela fibra e desenha tudo o que encontra no caminho: cada conector, cada emenda, o ponto onde a fibra termina. Trabalho num provedor de internet por fibra, então achei justo me apresentar do mesmo jeito.

Sou analista de dados na área de Governança. Na prática, escrevo os sistemas que respondem às perguntas difíceis da empresa. Quanto cada vendedor recebe este mês? Por que esse cliente cancelou? Qual caixa de rede caiu às 3h da manhã, e quem precisa saber disso antes de o cliente ligar?

**Procuro:** vaga de Analista de Dados ou Analytics Engineer.

## Em números

| Quanto | O quê |
|---:|:---|
| **1.019** | commits no Performa, o sistema que eu mantenho, desde abril de 2026 |
| **50** | telas e 50 módulos de backend nesse mesmo sistema |
| **73** | rotinas agendadas: fechamentos, alertas, avisos a clientes e envios para a diretoria |
| **414** | arquivos de teste automatizado |
| **17 mil** | ONUs acompanhadas pelo monitor de rede |
| **50+** | relatórios em Power BI entregues às áreas |

## Tabela de eventos

No laudo de um OTDR, cada evento da fibra vira uma linha da tabela. Estes são os meus.

| Evento | O que eu construí | Onde ver |
|---|---|---|
| **1. Dados do ERP**<br><sub>conector</sub> | ETL do ERP (IXC, MariaDB) para um PostgreSQL pensado para leitura, e mais de 50 relatórios em Power BI com DAX e Power Query | [Estoque](https://github.com/Leonardobrito95/estoque-dashboard)<br>[Power BI](https://github.com/Leonardobrito95/powerbi-relatorios) |
| **2. Atendimento**<br><sub>emenda</sub> | Painéis que juntam telefonia (MongoDB), CRM e ERP (MySQL): TMA, TME, desempenho por agente e o controle de quem recebeu o contato de pós-venda | [Comercial](https://github.com/Leonardobrito95/comercial-dashboard)<br>[Dash CTO](https://github.com/Leonardobrito95/dash-cto)<br>[Pós-instalação](https://github.com/Leonardobrito95/dashboard-pos-instalacao) |
| **3. A rede**<br><sub>conector</sub> | Monitor de 17 mil ONUs que separa queda de energia de rompimento de fibra, e o sistema de vistoria dos pontos de presença da rede, com prazo para cada pendência | [OTDR](https://github.com/Leonardobrito95/otdr-dashboard)<br>[Vistoria de POPs](https://github.com/Leonardobrito95/sistema-vistoria-pop) |
| **4. Performa**<br><sub>o maior pico</sub> | O sistema de gestão que a empresa usa no dia a dia, da diretoria ao atendimento | privado, detalhes abaixo |
| **5. IA**<br><sub>ganho</sub> | Agentes que respondem perguntas da operação em linguagem natural, com os dados pessoais removidos antes de chegar ao modelo | [Multiagente](https://github.com/Leonardobrito95/sistema-ia-multiagente) |

## Evento 4: Performa

Comecei o Performa em abril de 2026 para acabar com a comissão fechada em planilha. Ele cresceu porque cada área trazia o problema seguinte, e hoje é o lugar onde diretoria, gestores e operação leem os mesmos números.

**O que ele faz**
- Fecha a comissão e a premiação dos vendedores direto do ERP, com trilha de divergências e escalonamento quando ninguém decide.
- Mede churn, retenção e faturamento líquido contra a meta, e manda o resumo semanal para a diretoria.
- Acompanha o tempo de espera e de resposta do call center por fila, lendo a plataforma de atendimento.
- Avisa os clientes afetados por uma manutenção de rede, por WhatsApp e e-mail, 48 e 6 horas antes. A resposta automática de robô é reconhecida e não vira atendimento.
- Quando vários clientes da mesma OLT caem juntos, abre o incidente no grupo do NOC sozinho.
- Tem o C.A.I.O., um agente de IA que investiga perguntas da diretoria. Ele consulta primeiro o indicador oficial do sistema e só depois o dado bruto. O relatório em PDF é montado pelo servidor, não pelo modelo.

**Como ele é feito**
- Vue 3 e TypeScript no front, Express e TypeScript no backend, PostgreSQL com Prisma, e o banco do ERP só para leitura.
- O deploy roda a suíte de testes e o build, e volta sozinho para a versão anterior se a ativação falhar.
- Os testes rodam num ambiente neutro, com uma trava de rede que impede qualquer acesso ao banco de produção.
- As permissões são por setor e relidas do ERP a cada requisição. Quem muda de área perde o acesso na hora.

<details>
<summary>Como as peças se conectam</summary>

```mermaid
flowchart LR
  ERP[(ERP IXC<br/>só leitura)] --> R[73 rotinas agendadas]
  ATD[Plataforma de<br/>atendimento] --> R
  REDE[Gerência das OLTs] --> R
  R --> PG[(PostgreSQL)]
  PG --> API[API Express + TypeScript]
  API --> UI[Vue 3<br/>50 telas]
  API --> IA[C.A.I.O.<br/>agente de IA]
  R --> AV[Avisos por<br/>WhatsApp e e-mail]
```

</details>

O código é privado porque trabalha com dados de clientes. Mostro e explico numa conversa.

## Regras que a produção me ensinou

**Um número, uma definição.** O churn já foi calculado de mais de um jeito dentro da mesma empresa. Hoje ele tem uma definição escrita, combinada com a diretoria, e a tela mostra de onde cada número vem.

**Teste não encosta em produção.** Um teste automatizado chegou a escrever na base real. Desde então os testes rodam isolados, e o deploy confere isso antes de subir.

**O monitor também precisa de monitor.** A fonte de dados da rede já passou dias respondendo vazio sem ninguém perceber. Agora o sistema avisa quando a própria fonte para de responder, e cada tela mostra a idade do dado.

**A tela fala a língua de quem lê.** O sócio recebe a interpretação, a operação recebe o dado, e hipótese não aparece como fato para nenhum dos dois.

## Ferramentas

| Área | O que uso em produção |
|---|---|
| Dados | SQL em PostgreSQL, MySQL/MariaDB e MongoDB, modelagem para leitura, ETL agendado, Prisma |
| Análise e BI | Power BI (DAX, Power Query), pandas, Streamlit, Plotly |
| Backend | TypeScript com Express, Python com FastAPI e Flask |
| Frontend | Vue 3, TypeScript, Vite |
| IA | Claude e Gemini com chamada de ferramentas, RAG com pgvector, anonimização antes do modelo |
| Operação | Linux, systemd, Docker, nginx, Git, Vitest, integrações REST com ERP, atendimento e WhatsApp |

## Fora do expediente

Um app Android que lê a telemetria do meu carro pela porta OBD-II, só leitura e offline.

## Contato

[LinkedIn](https://www.linkedin.com/in/leonardobrito95/) · [leonardo.brito@outlook.com](mailto:leonardo.brito@outlook.com)
