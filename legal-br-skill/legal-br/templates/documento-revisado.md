# Modelo - documento revisado

Nome do arquivo de saída: `<nome-do-original>-REVISADO-AAAA-MM-DD.md`

---

# Revisão - [TÍTULO DO DOCUMENTO]

| | |
|---|---|
| Documento de origem | `[ARQUIVO]` |
| Tipo | [contrato / política / termo / regulamento / proposta] |
| Partes | [QUEM E QUEM] |
| Solicitante | [PREENCHER] |
| Data da revisão | [AAAA-MM-DD] |

## 1. Resumo executivo

Três a cinco linhas: o que é o documento, em que estado chegou e qual a recomendação geral.

**Situação:** [pronto para uso / pronto após ajustes / precisa de reescrita / precisa de advogado antes de qualquer uso]

| Severidade | Quantidade |
|---|---|
| Risco alto | [N] |
| Risco médio | [N] |
| Risco baixo | [N] |
| Pendências de validação | [N] |

> Preencha esta tabela **por último**, contando as classificações já fechadas da seção 3. Ela fica no topo e a análise que a alimenta vem depois, então quem preenche na ordem de leitura erra a contagem. É o erro que mais se repete aqui.

## 2. Contexto e premissas

**Fatos confirmados** - o que veio do documento ou foi informado.

- [FATO]

**Hipóteses de trabalho** - o que foi assumido por ausência de informação. Se alguma estiver errada, a análise muda.

- [HIPÓTESE]

**Premissas de incidência** - os fatos que acionam cada corpo de norma usado na análise. Declare uma vez aqui, com o fundamento e o motivo, e não repita em cada cláusula.

| Premissa | O que aciona | Por que alcança este caso |
|---|---|---|
| [Ex.: há relação de consumo] | [Ex.: CDC inteiro] | [Quem é fornecedor e quem é destinatário final, nos termos dos arts. 2º e 3º] |

Premissa que não se sustenta derruba tudo que se apoiava nela. Se o enquadramento for duvidoso, ele é a PENDÊNCIA DE VALIDAÇÃO, e a análise segue com a premissa declarada como hipótese.

## 3. Análise cláusula a cláusula

Repita o bloco abaixo para cada cláusula. Cláusula sem problema também entra, como "sem apontamento".

### Cláusula [N] - [TÍTULO]

**Texto original**

> [TRANSCRIÇÃO LITERAL]

**Classificação:** FATO LEGAL | INTERPRETAÇÃO | RECOMENDAÇÃO | RISCO | PENDÊNCIA DE VALIDAÇÃO

**Risco:** Alto | Médio | Baixo | -

**Apontamento**

[O problema, em linguagem direta. Se não houver, escrever "Sem apontamento."]

**Fundamento**

- Norma: [LEI, ARTIGO]
- Verificado em: `fontes/[CAMINHO]` ou [URL OFICIAL]
- Data da verificação: [AAAA-MM-DD]
- Incidência: [por que esta norma alcança estes fatos; "premissa [qual] da seção 2" basta quando o artigo não tem escopo próprio]
- Transcrição: > [TEXTO LEGAL LITERAL]

> A linha de incidência vira obrigatória, com a cláusula de escopo transcrita junto, quando o artigo ou o vizinho contém "para os fins desta Lei", "consideram-se", "aplica-se a", "desde que", ou um parágrafo que restringe o caput. Sem ela, os outros três elementos provam que a norma existe e nenhum prova que ela alcança o caso.

**Redação proposta**

> [TEXTO SUBSTITUTIVO]

**O que muda na prática**

[Efeito concreto da alteração.]

---

## 4. Cláusulas ausentes

Pontos que o documento deveria tratar e não trata.

| Tema | Por quê | Fundamento | Severidade |
|---|---|---|---|
| [TEMA] | [MOTIVO] | [NORMA + FONTE] | [Alta/Média/Baixa] |

## 5. Campos a preencher

Dados que dependem da empresa ou do cliente e não podem ser inventados.

- [ ] `[PREENCHER]` - [ONDE APARECE E O QUE É]

## 6. Requisitos para implementação

Quando o documento estiver ligado a uma funcionalidade de software.

- [ ] [AÇÃO CONCRETA NO PRODUTO]

## 7. Pendências de validação

O que o agente **não** conseguiu confirmar. Encaminhado em `[CONSULTA-ADVOGADO-...md]`.

Se não houver nenhuma, escreva "Nenhuma - todos os pontos foram verificados em fonte oficial" e siga em frente. Não invente ressalva para preencher a seção.

| # | Questão | Por que não foi possível concluir | Impacto |
|---|---|---|---|
| 1 | [QUESTÃO] | [MOTIVO] | [IMPACTO] |

## 8. Fontes verificadas

| Norma / ato | Artigo | Onde foi verificado | Data |
|---|---|---|---|
| [NORMA] | [ART.] | `fontes/[CAMINHO]` ou [URL] | [AAAA-MM-DD] |

## 9. Documento revisado - texto integral

Versão consolidada, já com as redações propostas aplicadas e os `[PREENCHER]` marcados.

---

> **Só se houver pendência:** colar aqui o bloco de `templates/sinalizacao-revisao.md`.
>
> Documento sem pendência termina na seção 9. Sem ressalva, sem rodapé, sem aviso de autoria.
