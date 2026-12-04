# Zoneamento de Endereços Rurais – Comarca de Novo Acordo/TO

Ferramenta para localizar imóveis rurais e gerar os dados de zoneamento (Cidade, CEP, Bairro, Logradouro e quilometragem de ida e volta) dos municípios da Comarca de Novo Acordo: Novo Acordo, Lizarda, São Félix do Tocantins, Santa Tereza do Tocantins, Aparecida do Rio Negro, Rio Sono e Lagoa do Tocantins.

## Como usar
Abra o site (GitHub Pages) e informe Lote, Loteamento, Gleba, Etapa e Matrícula, ou envie a certidão de inteiro teor (PDF), ou digite latitude e longitude.

## Dados
- **SIGEF** – parcelas certificadas, GeoPortal do INCRA (geoportal.incra.gov.br), extraídas em 04/12/2026.
- **SNCI** – certificações anteriores a 2013, INCRA (arquivo de 16/10/2026).
- Limites municipais: IBGE (via tbrugz/geodata-br).
- Shapefiles recortados: `dados/Imoveis_SIGEF_SNCI_Comarca_Novo_Acordo.zip` (SIRGAS 2000).

A quilometragem é estimada (linha reta × fator de estrada) e deve ser conferida. Os dados não substituem a matrícula nem a consulta oficial ao SIGEF.
