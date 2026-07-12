# Xianyu Import Helper (Goofish Helper)

App Android nativo (Kotlin + Jetpack Compose) para ajudar importadores brasileiros a analisar
anúncios do Xianyu/Goofish: extrai dados do anúncio, converte preços CNY → BRL com todas as
taxas de importação, avalia a confiança do vendedor e alerta sobre riscos de MDM/lacre.

## Stack
- Kotlin 100%, Jetpack Compose + Material 3 (dark/light automático)
- MVVM + Clean Architecture (data / domain / ui)
- Hilt (injeção de dependência)
- Room (histórico e configuração de taxas persistidos localmente)
- Navigation Compose
- WebView com User-Agent mobile + `evaluateJavascript` para extrair o DOM do anúncio

## Estrutura
```
app/src/main/java/com/xianyuhelper/app/
├── data/
│   ├── model/        # ProdutoXianyu, Vendedor, ConfiguracaoTaxas
│   ├── local/         # Room: Entities, DAO, AppDatabase
│   ├── repository/    # ProdutoRepository (interface + impl) e mappers
│   └── scraper/        # WebView + parser de preço/vendas (XianyuWebViewParser)
├── domain/usecase/     # ConversorPrecoUseCase, VendedorScoreUseCase (regra VIP >10k vendas)
├── di/                 # Módulos Hilt (Room, Repository)
└── ui/
    ├── theme/          # Color, Type, Theme (Material 3)
    ├── components/     # ProdutoResumoCard, VendedorScoreCard, ChecklistSegurancaCard
    ├── navigation/      # NavGraph (Home → Análise → Histórico)
    └── screens/
        ├── home/        # Input do link + WebView invisível de extração
        ├── analise/      # Calculadora de custos, score, checklist de segurança
        └── historico/    # Lista de análises salvas + filtro de favoritos
```

## Como abrir
1. Extraia o .zip.
2. Abra a pasta `XianyuImportHelper` no Android Studio (Koala ou mais recente).
3. Deixe o Gradle sincronizar (ele vai baixar Compose BOM 2024.06, Hilt 2.51.1, Room 2.6.1 etc.
   via `google()` e `mavenCentral()`).
4. Rode em um emulador ou device com Android 8.0+ (minSdk 26).

## Pontos de atenção importantes
- **Seletores do WebView (`XianyuWebViewParser.kt`)**: o Xianyu não tem API pública, então a
  extração usa seletores CSS best-effort (`.price`, `.item-title`, etc.). Como o Xianyu/Goofish
  muda o DOM com frequência, é bem provável que você precise ajustar os seletores no script
  `JS_EXTRACTION_SCRIPT` depois de inspecionar a página mobile real (use o Chrome DevTools
  remoto em `chrome://inspect` apontando pro WebView do app).
- **Faixas de preço**: `ExtractorPrecoTexto.extrairFaixaCny` já lida com textos como
  "949 - 1299" e preço único "¥499".
- **Regra VIP**: `VendedorScoreUseCase` marca VIP/Super Confiável para vendedores com mais de
  10.000 vendas E ≥95% de avaliações positivas — ajuste os limites em `companion object` se
  quiser calibrar diferente.
- **Alerta de MDM**: fica vermelho e crítico sempre que o checkbox "Vendedor garante que NÃO
  tem MDM" não estiver marcado — por padrão ele começa desmarcado (postura conservadora).
- Cada análise extraída é salva automaticamente no histórico (Room); o usuário pode favoritar
  ou remover depois na tela de Histórico.

## Próximos passos sugeridos
- Adicionar testes unitários para `ConversorPrecoUseCase` e `VendedorScoreUseCase`.
- Cache/atualização periódica da cotação do Yuan via alguma API de câmbio.
- Melhorar a extração de avaliações negativas do vendedor (hoje só vem número de vendas do DOM
  básico; avaliação positiva/negativa fica com valor default até input manual).
