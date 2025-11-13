# Dashboard Financeiro Nubank

Um dashboard interativo para análise de gastos baseado em extratos do Nubank.

## Funcionalidades

- 📤 **Upload de múltiplos arquivos CSV** do Nubank
- 📊 **Gráficos interativos** de categorias e evolução temporal
- 🏆 **Rankings** de estabelecimentos mais gastos e frequentes
- 🔍 **Filtros avançados** por período, categoria e estabelecimento
- 💾 **Armazenamento local** dos dados processados
- 📈 **Estatísticas detalhadas** de gastos e receitas
- 📄 **Exportação** de relatórios em CSV

## Como usar

1. Faça o upload dos arquivos CSV do Nubank
2. Os dados serão processados e categorizados automaticamente
3. Use os filtros para analisar períodos específicos
4. Visualize os gráficos e estatísticas
5. Exporte relatórios se necessário

## Estrutura de arquivos
dashboard-financeiro/
├── index.php # Página principal
├── processar_dados.php # Processamento dos CSVs
├── dashboard.js # Lógica do dashboard
├── style.css # Estilos
├── uploads/ # Diretório de uploads
└── README.md # Este arquivo
## Requisitos

- PHP 7.4 ou superior
- Servidor web com suporte a PHP
- JavaScript habilitado no navegador

## Instalação

1. Coloque os arquivos em um diretório acessível pelo servidor web
2. Certifique-se que o diretório `uploads/` tem permissão de escrita
3. Acesse o arquivo `index.php` através do navegador

## Formatos suportados

- Arquivos CSV do Nubank com colunas: date, title, amount