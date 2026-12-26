# Gemma 3 270M (it) com vocabulário só em português

Versão do Gemma 3 270M instruct com o vocabulário podado: 262.144 → 36.688 palavras, escolhidas pelo uso em português (cobre 99,15% de um texto da Wikipédia em português). O resto cai em bytes, então nada quebra. O arquivo GGUF Q8_0 tem 132,6 MB (o original em Q8_0 tem 291,5 MB). Nos testes, o resumo saiu idêntico ao do modelo original.

## Download
Arquivo `gemma3-270m-it-pt-Q8_0.gguf` na aba **Releases** (não está no repositório por causa do tamanho).

## Atenção
- Os ids das palavras mudaram: use o vocabulário que vem dentro do GGUF.
- Teste feito com um único texto. Falta a bateria completa.

## Licença
Este é um modelo derivado do Gemma, da Google. O uso e a redistribuição estão sujeitos aos [Termos de Uso do Gemma](https://ai.google.dev/gemma/terms) e à [Política de Uso Proibido](https://ai.google.dev/gemma/prohibited_use_policy). Quem receber o modelo deve receber também estes termos. Foi modificado em relação ao original (vocabulário reduzido).

Gemma is provided under and subject to the Gemma Terms of Use found at ai.google.dev/gemma/terms.
