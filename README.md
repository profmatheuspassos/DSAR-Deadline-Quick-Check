# Privacy QuickCheck

Calculadora de prazos de resposta a pedidos de titulares de dados no âmbito do Regulamento Geral sobre a Proteção de Dados (RGPD). A aplicação inclui pedidos de acesso (DSAR, do inglês *Data Subject Access Request*) e outros pedidos associados aos artigos 15.º a 22.º do RGPD. A interface e os documentos gerados estão disponíveis em português e inglês.

![Exemplos rápidos da calculadora de prazos](public/assets/aistudio/Captura_de_Tela_2026-11-21_a_s_13.12.52_689d0848.png)

## Como usar

1. Selecione a jurisdição, informe a data de recebimento e escolha o artigo do RGPD correspondente ao pedido.
2. Se for o caso, selecione uma prorrogação de um ou dois meses. Para simular uma suspensão por dúvida de identidade ou necessidade de esclarecimento do escopo, informe a duração em dias corridos (de 0 a 365). O checklist também permite sinalizar complexidade, volume elevado ou um pedido manifestamente infundado ou excessivo.
3. Confira o prazo ordinário, a data-limite para comunicar prorrogação ou recusa e, quando aplicável, o prazo prorrogado. A simulação de suspensão exibe as datas ajustadas ao lado dos prazos originais.
4. Copie o resumo, consulte ou baixe a trilha de auditoria em `.txt`, ou exporte os prazos em `.ics`. Quando a opção correspondente estiver ativa, a aplicação oferece modelos de comunicação de prorrogação, pedido de esclarecimento ou verificação de identidade, e recusa ou cobrança de taxa.

## Regras de cálculo e cobertura

- O dia do recebimento fica fora da contagem. O prazo ordinário corresponde a um mês civil a partir da data de recebimento. Se o dia correspondente exceder a duração do mês de destino, o cálculo usa seu último dia.
- O prazo prorrogado é calculado somando dois ou três meses à data original de recebimento. Se a data de vencimento cair em sábado, domingo ou feriado nacional da base, o prazo passa ao próximo dia útil.
- Na simulação de suspensão, os dias informados são somados à data nominal antes do ajuste por fim de semana ou feriado. A data-limite para comunicar prorrogação ou recusa permanece vinculada ao prazo ordinário sem suspensão.
- A [base de feriados nacionais](src/data/eee_holidays.json) (v1.0.1) cobre 2026 a 2028 para Alemanha, Espanha, Estônia, Finlândia, França, Itália, Letônia, Lituânia, Países Baixos e Suécia. Feriados regionais e municipais exigem verificação local. Para anos fora da cobertura, a aplicação sinaliza a limitação e ajusta somente os fins de semana nas datas desses anos.

**Exemplo.** Para um pedido recebido na França em 31/01/2026, o prazo ordinário nominal é 28/02/2026. Como cai em um sábado, o vencimento passa a 02/03/2026. Com um mês adicional, o prazo prorrogado termina em 31/03/2026.

Use os resultados como apoio à análise do caso. A aplicação calcula datas conforme as opções selecionadas. A decisão sobre o cabimento de uma prorrogação, suspensão, recusa ou taxa exige avaliação do caso concreto.

Referências para o cálculo de prazos. [Artigo 12.º do RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=pt) · [Regulamento n.º 1182/71, artigo 3.º](https://eur-lex.europa.eu/legal-content/PT/TXT/?uri=CELEX%3A31971R1182) · [Diretrizes 01/2022 do CEPD sobre o direito de acesso](https://www.edpb.europa.eu/documents/guideline/guidelines-012022-on-data-subject-rights-right-of-access_en)

## Privacidade e uso offline

O cálculo e a geração de documentos ocorrem no navegador, sem chamadas a APIs externas. O `localStorage` guarda idioma, tema e jurisdição padrão.

A aplicação é uma PWA instalável em navegadores compatíveis. O uso offline fica disponível após o primeiro carregamento e a preparação do cache pelo *service worker*.

## Link compartilhável

Ao copiar o endereço da página, você compartilha os parâmetros do cálculo atual. Quem abrir o link verá estes campos preenchidos:

| Parâmetro | O que representa |
| --- | --- |
| `receiptDate` | Data de recebimento do pedido, no formato `AAAA-MM-DD`. |
| `jurisdiction` | Jurisdição selecionada. |
| `requestType` | Artigo do RGPD correspondente ao direito selecionado. |
| `extensionMonths` | Meses adicionais de prorrogação, de 0 a 2. |
| `suspensionDays` | Dias efetivos de suspensão, de 0 a 365. O valor é 0 quando a suspensão está desativada. |

Os valores ficam visíveis no endereço. Use datas fictícias ao publicar exemplos.

## Executar localmente

Use [Bun](https://bun.sh/) para instalar as dependências registradas no `bun.lock`. A aplicação usa React, TypeScript, Vite e Tailwind CSS. A execução local dispensa chaves de API e configuração de `.env`.

```bash
git clone https://github.com/profmatheuspassos/DSAR-Deadline-Quick-Check.git
cd DSAR-Deadline-Quick-Check
bun install --frozen-lockfile
bun run dev
```

Abra [http://localhost:3000](http://localhost:3000).

```bash
bun run lint     # Verifica os tipos TypeScript
bun run build    # Gera os arquivos estáticos em dist/
bun run preview  # Serve o build localmente para conferência
```

## Estrutura do projeto

| Caminho | Conteúdo |
| --- | --- |
| [`src/engine/`](src/engine/) | Cálculo de prazos, formatação da trilha de auditoria, modelos de comunicação e exportação de calendário |
| [`src/data/eee_holidays.json`](src/data/eee_holidays.json) | Calendário de feriados usado pelo motor de cálculo |
| [`src/components/`](src/components/) | Formulário, resultados, trilha de auditoria e configurações |
| [`src/i18n/`](src/i18n/) | Textos da interface em português e inglês |
| [`vite.config.ts`](vite.config.ts) | Configuração do Vite, do manifesto e do cache da PWA |

## Licença

O código é disponibilizado sob a [licença MIT](LICENSE).
