# GPU alugada ou API sem censura para programar com GLM e DeepSeek

Preços coletados em 30/12/2026, em dólares. Cenário: agente de código em omp ou opencode, 3 a 5 h por dia, teto de US$ 30 a 150 por mês, para CTF e pentest autorizado.

## Conclusão

1. **Alugar GPU sai mais caro que o abliteration.ai para rodar o mesmo modelo.** O DeepSeek V4.1 Flash 1214 custa cerca de US$ 175 por mês no abliteration.ai e US$ 430 ou mais em GPU alugada.
2. **A GPU só empata ou ganha com um modelo inferior.** O GLM-5.3-Flash, comprimido a cerca de 2 bits por peso, roda em 4x RTX 3090 a partir de US$ 125 por mês. Com 4 h por dia, só 4 das 11 ofertas confiáveis ficaram abaixo de US$ 150, nenhuma em datacenter.
3. **Há uma terceira opção bem mais barata: a API da Venice**, com o `deepseek-v4-1-flash-1214-unrestricted`. Sai por cerca de US$ 23 por mês, 7 a 8 vezes menos que o abliteration.ai com o mesmo modelo de base. É a mais barata para quem paga por uso, com as ressalvas da seção sobre a Venice.
4. **O abliteration.ai Flash cabe no teto até uns 6 milhões de tokens por hora**, ou no uso típico de 3 h por dia (US$ 131). Com 4 a 5 h por dia, passa. O modelo dele baseado no GLM-5.3 passa de US$ 200 até em uso leve.

Nenhuma opção atende às quatro prioridades juntas (custo, sem recusas, privacidade, qualidade). Em todas as APIs, o código passa por um terceiro.

**Com vários subagentes, mensalidade fixa e sem recusas como exigência**, sobram dois planos:

- **NanoGPT Pro, US$ 12:** inclui versões do DeepSeek 1214 sem recusas, e os [termos](https://nano-gpt.com/terms) permitem uso comercial, o que cobre bug bounty pago. Cota de cerca de 9 h por semana com um agente.
- **Venice Plus, US$ 68:** cota para cerca de 3 agentes, 4 h por dia. Fica para CTF e laboratório, porque os termos falam em uso não comercial.

Os dois juntos somam US$ 80. Se as recusas de fábrica forem aceitáveis, a Synthetic Standard, de US$ 30, rende mais.

**O quanto "sem recusas" é real.** O autor do [modelo que a Venice usa](https://huggingface.co/OBLITERATUS/DeepSeek-V4.1-Flash-1214-OBLITERATED) relata 0,4% de recusas diretas em 1.000 pedidos adversariais e nenhuma falha em 130 de segurança ofensiva, em teste próprio. O serviço ainda pode aplicar regras por cima do modelo: o abliteration.ai, por exemplo, mantém bloqueios para exploração infantil e autolesão.

## Subagentes com mensalidade fixa

Capacidade calculada para 120 h por mês, com 90% de cache e 1% de saída. Um agente típico consome cerca de 7 milhões de tokens por hora.

| Plano | US$/mês | Modelo | Capacidade | Recusas | Ressalva |
|---|---:|---|---:|---|---|
| [Venice Plus](https://venice.ai/pricing) | 68 | DeepSeek 1214 Unrestricted | 22 M/h | Reduzidas | Termos citam uso pessoal e não comercial; limite de requisições só aparece na conta |
| **[Synthetic Standard](https://synthetic.new/pricing)** | **30** | DeepSeek 1214 | 22 M/h, segundo o site | De fábrica | Cota semanal |
| [Synthetic Big](https://synthetic.new/pricing) | 90 | DeepSeek 1214 | Sem cota no modo lento, até 5 em paralelo | De fábrica | Modo em beta, "muito mais lento" |
| [Z.ai Pro](https://docs.z.ai/devpack/overview) | cerca de 80 | GLM-5.4 | 27 M/h fora de pico | De fábrica | omp fora da lista de ferramentas; preço de terceiros |
| [OpenCode Go](https://opencode.ai/docs/go) | 10 | DeepSeek 1214 | 35 M/h fora de pico | De fábrica | Exige liberar a região "Global"; acordo de retenção zero renovado mês a mês |
| [NanoGPT Pro](https://nano-gpt.com/subscription) | 12 | Versões abliterated do DeepSeek 1214 | 2 M/h | Reduzidas | 60 milhões de tokens de entrada por semana; cache conta inteiro |

- **Venice Plus:** a mensalidade vira US$ 75 em créditos, que valem na API e acumulam por dois meses. Sem saldo avulso, a API para quando o crédito acaba, sem cobrança extra. A conta usa o preço cheio do modelo.
- **Synthetic:** [não armazena prompts enviados pela API](https://synthetic.new/policies/privacy). No omp, o modo sem cota é o modelo `infinite:small:vision`.
- **omp 19.9.0:** reconhece os provedores `venice`, `synthetic`, `opencode-go` e `nanogpt`.

**GPU em datacenter para o mesmo fim** (Vast.ai, 4 h por dia):

| Máquina | US$/h | US$/mês | Em paralelo |
|---|---:|---:|---|
| 4x RTX 3090 | 1,22 | 167 | 4 agentes a cerca de 28 tokens/s cada, GLM-5.3-Flash a 2 bits |
| 2x RTX PRO 6000 | 3,91 | 695 | DeepSeek 1214 comprimido, sem medição em paralelo |
| 4x RTX PRO 6000 | 7,72 a 8,11 | 1.131 a 1.163 | [184 tokens/s somando 8 pedidos, 4 rodando por vez](https://deploy.helix.ml/blog/glm53-flash-on-rtx-pro-6000-part-1), GLM-5.3-Flash a 4 bits |

## Comparação

Uso típico: 120 h por mês e 7 milhões de tokens por hora, com 90% da entrada lida do cache.

| Opção | US$/mês típico | Leve a pesado | Qualidade | Recusas | Privacidade |
|---|---:|---:|---|---|---|
| **Venice, DeepSeek V4.1 Flash 1214 Unrestricted** | **23** | 10 a 53 | Alta | Reduzidas | Retenção zero por contrato |
| Venice, DeepSeek V4.1 Flash 1017 Abliterated E2EE | 25 a 49 | 11 a 113 | Versão anterior | Reduzidas | Enclave isolado; ver ressalva |
| Venice, GLM-5.3-Flash Uncensored | 22 a 41 | 9 a 94 | Média | Reduzidas | Retenção zero por contrato |
| Aluguel de 1x RTX 5090 + 96 GB de RAM, GLM-5.3-Flash | 115 a 295 | fixo por hora | Média, comprimido | Reduzidas | Depende do dono da máquina |
| Aluguel de 4x RTX 3090, GLM-5.3-Flash | 125 a 260 | fixo por hora | Média, comprimido | Reduzidas | Depende do dono da máquina |
| abliteration.ai `large-flash-v2` (DeepSeek 1214) | 175 | 75 a 400 | Alta | Reduzidas | Retenção zero por padrão |
| Aluguel de 2x RTX PRO 6000, DeepSeek 1214 | 430 a 739 | fixo por hora | Alta, comprimido | Reduzidas | Depende do dono da máquina |
| abliteration.ai `large-v2` (GLM-5.3) | 516 | 221 a 1.179 | Alta | Reduzidas | Retenção zero por padrão |
| *Referência:* DeepSeek oficial, fora de pico | 20 | 8 a 45 | Alta | De fábrica | Não verificada |
| *Referência:* Z.ai, GLM-5.3 ou 5.4 por token | 348 | 149 a 795 | Alta | De fábrica | Não verificada |

A coluna de qualidade resume os testes citados mais abaixo, feitos com os modelos originais. O aluguel inclui GPU, disco, tráfego e uma partida por dia, em ofertas da Vast.ai com confiabilidade de 95% ou mais.

Preços por milhão de tokens (entrada / cache / saída): [abliteration.ai](https://abliteration.ai/pricing) Flash 1,00 / 0,10 / 2,00 e GLM 3,00 / 0,30 / 5,00; [Venice](https://docs.venice.ai/overview/pricing) 1214 Unrestricted 0,15 / 0,0075 / 0,60; [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing) 0,15 / 0,003 / 0,60; [Z.ai](https://docs.z.ai/guides/overview/pricing) 1,40 / 0,26 / 4,40.

**Planos do abliteration.ai.** Os de US$ 20 e US$ 50 por mês devolvem o mesmo valor em créditos, com 2,5% e 5% de desconto no uso. O Pro começa em US$ 200, acima do teto. Também dá para usar sem assinatura.

**Atenção ao preço da Venice.** A [página do modelo](https://venice.ai/models/deepseek-v4-1-flash-1214-unrestricted) anuncia metade do preço "até 23/12/2026", mas a API pública ainda mostrava o valor promocional em 30/12. A tabela usa o preço cheio no 1214; se a promoção continuar valendo, ele cai para US$ 12. Nas outras duas linhas da Venice a faixa vai do preço promocional ou da API ao preço cheio.

A Venice também revende os modelos do abliteration.ai. Com a promoção sai mais barato que comprar direto (Flash por cerca de US$ 109 por mês); sem ela, o Flash fica 25% mais caro.

## Como a conta foi feita

**Volume.** Não achei medição pública de tokens por hora de trabalho, então estimei:

- A Anthropic informa [US$ 13 por desenvolvedor por dia ativo](https://code.claude.com/docs/en/costs), abaixo de US$ 30 para 90% dos usuários.
- Um usuário publicou [108,5 milhões de tokens por US$ 50,88 em uma semana](https://builder.aws.com/content/3NWvV1fvCknG0iMPVM5V2wbKjnW/where-my-claude-code-tokens-went-and-how-to-cut-the-waste), ou US$ 0,47 por milhão.
- 13 ÷ 0,47 ≈ 28 milhões por dia. Em 4 h, dá 7 milhões por hora. Usei 3 milhões como leve e 16 milhões como pesado.
- Outro usuário publicou [3,3 bilhões de tokens por US$ 6.744](https://dev.to/singyee/i-analyzed-187-claude-code-sessions-6744-worth-of-tokens-heres-where-they-actually-went-2ae5), ou US$ 2,04 por milhão. Por esse dado, o típico cairia para 1,6 milhão por hora, e o abliteration.ai Flash custaria cerca de US$ 40 por mês. A ordem entre as APIs não muda, mas o aluguel fica ainda menos vantajoso.

**Cache.** O agente reenvia a conversa inteira a cada passo, por isso quase toda a entrada é repetida e cobrada como cache. O opencode teve [89% de acerto de cache](https://www.requesty.ai/data/coding-agent-cache-hit-rate-apr-2026/data.md) em abril de 2026. Usei 90%, com 1% de saída.

**Exemplo, abliteration.ai Flash.** 840 milhões de tokens por mês: 8,4 de saída e 831,6 de entrada.

- Entrada nova (10%): 83,2 × US$ 1,00 = US$ 83
- Entrada em cache (90%): 748,4 × US$ 0,10 = US$ 75
- Saída: 8,4 × US$ 2,00 = US$ 17
- Total: **US$ 175**

**Quando a GPU empata.** A oferta mais barata de 4x RTX 3090 (US$ 125 por mês) empata com o abliteration.ai Flash a 5 milhões de tokens por hora, com um modelo inferior. Contra a Venice 1214 o empate só vem perto de 40 milhões por hora, acima do que essas máquinas processam. Se o cache cair para 70%, o abliteration.ai Flash sobe para US$ 324 e a Venice para US$ 47.

## O que roda em GPU alugada

Os pesos originais são grandes: GLM-5.3 tem 756 GB, DeepSeek V4.1 Flash 510 GB e GLM-5.3-Flash 328 GB. Para caber no orçamento é preciso usar versões comprimidas.

| Máquina na Vast.ai | Modelo abliterated | Velocidade medida | US$/h com disco |
|---|---|---:|---:|
| 4x RTX 3090 | [GLM-5.3-Flash, 2,05 bits](https://huggingface.co/alesha-pro/GLM-5.3-Flash-abliterated-exl3-2.05bpw), 256 mil de contexto | 75 tokens/s | 0,74 a 1,93 |
| 1x RTX 5090 + 96 GB de RAM | [GLM-5.3-Flash Maya-M](https://huggingface.co/DmitryDB/GLM-5.3-Flash-apex-flash-1-abliterated-Maya-GGUF) | [cerca de 30 tokens/s](https://github.com/mw00/project-maya) | 0,76 a 1,41 |
| 2x RTX PRO 6000 | [DeepSeek 1214, pacote 128G](https://huggingface.co/disillusioned/DeepSeek-V4.1-Flash-1214-abliterated-Basalt-128G) | 120 tokens/s | 2,74 a 4,24 |

As velocidades são relatos de usuários, cada um em uma máquina própria. A de 75 tokens/s usou um ajuste de driver que normalmente não se aplica em contêiner alugado, então espere leitura de contexto mais lenta. A da RTX 5090 foi medida com o modelo original. No uso pesado, a RTX 5090 não dá conta e as 4x RTX 3090 ficam no limite.

Com compressão mais leve (4 bits), o GLM-5.3-Flash precisa de 4x RTX PRO 6000: de US$ 4,74 por hora ([Verda](https://verda.com/pricing), interrompível) a US$ 10,76 ([RunPod](https://www.runpod.io/pricing)). Os US$ 150 pagariam 14 a 32 horas por mês.

**Custos que não aparecem no preço por hora:**

- **Partida:** baixar e carregar o modelo leva de 15 a 37 minutos nas ofertas de 4x RTX 3090 (estimativa pela rede de cada uma), com a GPU sendo cobrada.
- **Tráfego:** cada anfitrião cobra o download à parte. Baixar 85 GB todo dia somou de US$ 0 a 83 por mês, conforme a oferta.
- **Máquina parada:** para não baixar de novo, dá para manter a instância desligada, mas a [Vast.ai cobra o disco](https://docs.vast.ai/documentation/instances/pricing) mesmo assim. A US$ 0,20 a 0,27 por GB, 130 GB custam US$ 26 a 35 por mês.
- **Disponibilidade:** as ofertas somem rápido. A RTX 5090 de US$ 115 por mês saiu do ar em poucos minutos e restou só a de US$ 295.
- **Datacenter:** a oferta mais barata de 4x RTX 3090 em datacenter ficou em US$ 167 por mês.

## Qualidade e recusas

- **O modelo mais barato também é o mais bem avaliado entre os Flash.** No índice da Artificial Analysis, o [DeepSeek 1214 marca 40](https://artificialanalysis.ai/models/deepseek-v4-1-flash) e o [GLM-5.3-Flash marca 26](https://artificialanalysis.ai/models/glm-5-3-flash).
- **O GLM-5.3 completo ganha por pouco do Flash.** No [SWE-bench da Vals](https://www.vals.ai/benchmarks/swebench), faz 95,4% contra 92,0%.
- **Remover recusas quase não reduz a capacidade.** Em teste da [Anthropic com o GLM-5.3](https://www.anthropic.com/research/glm-5-3-and-the-spread-of-advanced-cyber-capabilities), a recusa a pedidos nocivos caiu de mais de 90% para 2% a 12%, com perda de poucos pontos em uma avaliação de segurança.
- **Talvez você não precise de um modelo sem recusas.** Um [estudo com DeepSeek e GLM](https://arxiv.org/abs/2611.40063) não achou vantagem consistente das versões abliterated em tarefas de segurança. Não encontrei medição de recusa em CTFs legítimos.

## Venice: o que pesar antes de assinar

- **Uso comercial:** os [termos](https://venice.ai/legal/tos) (seção 7.1) dão licença "somente para uso pessoal e não comercial", inclusive para gerar chaves de API. Bug bounty com recompensa fica em zona cinzenta; vale confirmar com o suporte.
- **Privacidade questionada:** em novembro de 2026, o pesquisador [KTibow mostrou](https://github.com/KTibow/venetian-recursion) que modelos de imagem anunciados como "self-hosted" rodavam em terceiros. O fundador [confirmou o uso de parceiros](https://www.coingabbar.com/en/venice-ai-privacy-allegations-researcher-probe-voorhees-reply) com contrato de retenção zero e contestou as falhas de criptografia. O teste não prova que prompts foram guardados. Não encontrei auditoria independente publicada.
- **Opinião de pentesters:** a [Include Security](https://blog.includesecurity.com/2026/10/abliterated-models-in-appsec-pentesting/) comparou o GLM-5.3 original com o `abliterated-model-large-v2`, que a Venice revende. O original não recusou nenhum dos cinco exploits pedidos e achou mais falhas; o abliterated acertou 4 de 5 exploits na primeira tentativa, contra 2 de 5, mas tendeu mais a ações destrutivas e a sair do escopo. Para eles, o modelo original continua sendo o melhor padrão.

## Privacidade

- **Venice "Private":** promete [retenção zero por contrato](https://docs.venice.ai/overview/privacy), mas parte dos modelos roda em [parceiros como Baseten e DeepInfra](https://venice.ai/subprocessors). Em 26/11/2026, pesquisadores acusaram a empresa de esconder isso; o [fundador confirmou o uso de parceiros](https://cryptonews.net/news/analytics/33812004/), negou que haja armazenamento e a documentação foi corrigida. Não achei auditoria independente. Evite enviar segredos ou dados reais de alvos. O modelo E2EE roda em enclave isolado, mas a criptografia ponta a ponta [precisa ser feita pelo cliente](https://docs.venice.ai/guides/features/tee-e2ee-models). omp e opencode enviam texto puro, então o pedido ainda passa legível pela API da Venice.
- **abliteration.ai:** [não armazena prompts por padrão](https://abliteration.ai/data-handling), exceto em buscas na web, que vão a terceiros.
- **Vast.ai:** alugar não é o mesmo que rodar em casa. A máquina é de outra pessoa, e a documentação consultada não diz se o anfitrião consegue ler o contêiner. Para dados de cliente, use só ofertas de datacenter, que passaram do teto.

## Configuração

Testei se as ferramentas reconhecem os modelos (omp 19.9.0 e opencode 1.19.6). Não fiz chamadas reais, que exigem chave paga.

**omp.** A Venice já vem integrada, com o modelo recomendado na lista:

```bash
export VENICE_API_KEY=...
omp models venice                  # deve listar deepseek-v4-1-flash-1214-unrestricted
```

O abliteration.ai também é integrado, mas a lista do omp não trazia o Flash v2. Para ele e para a GPU alugada, crie `~/.omp/agent/models.yml`:

```yaml
providers:
  gpu:
    baseUrl: http://127.0.0.1:30000/v1
    api: openai-completions
    auth: none
    models:
      - id: glm-5.3-flash
        name: GLM-5.3-Flash abliterated
        reasoning: true
        contextWindow: 262144
        maxTokens: 32768
        compat:
          requiresReasoningContentForToolCalls: true
  ablit:
    baseUrl: https://api.abliteration.ai/v1
    api: openai-completions
    apiKey: ABLITERATION_API_KEY
    models:
      - id: abliterated-model-large-flash-v2
        name: Abliterated Large Flash v2
        reasoning: true
        contextWindow: 1048576
        maxTokens: 131072
        cost: { input: 1, output: 2, cacheRead: 0.1, cacheWrite: 1 }
```

Para a GPU, abra antes um túnel: `ssh -p PORTA root@HOST -L 30000:localhost:30000`. A opção `requiresReasoningContentForToolCalls` serve para evitar um [erro 400 relatado](https://github.com/can1357/oh-my-pi/issues/16426) em conversas com ferramentas.

**opencode.** A documentação atual mostra a chave `providers`, que a versão 1.19.6 ignora sem avisar. Este formato funcionou, em `opencode.jsonc`, com a mesma variável `VENICE_API_KEY`. O abliteration.ai já aparece no catálogo como `abliteration-ai`.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "venice/deepseek-v4-1-flash-1214-unrestricted",
  "provider": {
    "venice": {
      "models": {
        "deepseek-v4-1-flash-1214-unrestricted": {
          "name": "DeepSeek V4.1 Flash 1214 Unrestricted",
          "tool_call": true,
          "reasoning": true,
          "limit": { "context": 1000000, "output": 32768 }
        }
      }
    },
    "gpu": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "GPU alugada",
      "options": { "baseURL": "http://127.0.0.1:30000/v1" },
      "models": {
        "glm-5.3-flash": {
          "name": "GLM-5.3-Flash abliterated",
          "tool_call": true,
          "reasoning": true,
          "limit": { "context": 262144, "output": 32768 }
        }
      }
    }
  }
}
```

**Plano de assinatura da Z.ai** (a partir de US$ 18 por mês, com os modelos originais): a [lista oficial de ferramentas](https://docs.z.ai/devpack/tool/others) inclui opencode e Pi, mas não cita o omp. Usar ferramenta fora da lista pode restringir os benefícios do plano.

## Próximo passo

Assine um mês do NanoGPT Pro e use o `deepseek/deepseek-v4.1-flash-1214-uncensored` em uma máquina de laboratório. Olhe no painel os tokens por hora e o acerto de cache, e anote as recusas. Se a cota semanal acabar cedo, some a Venice Plus. Se a qualidade agradar, não há motivo financeiro para alugar GPU.

## O que não foi confirmado

- Preço da Venice depois do fim anunciado da promoção.
- Limites de requisições simultâneas da Venice, do OpenCode Go e da Z.ai, e a velocidade do modo sem cota da Synthetic.
- Taxa de recusa dos modelos sem censura em teste independente. Os números disponíveis são dos próprios autores.
- Consumo real de tokens. O valor de 7 milhões por hora é estimativa.
- Desempenho dos modelos comprimidos em máquinas da Vast.ai; nada foi alugado.
- Qualidade em código das versões a 2 bits. Só há medida de semelhança com o original: a de 4x RTX 3090 escolhe o mesmo token seguinte em cerca de 88% dos casos.
- Preços da Vast.ai mudam a cada hora; estes são de uma consulta única.
