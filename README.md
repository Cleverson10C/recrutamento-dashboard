# 📊 Painel de Recrutamento

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-C73535?style=for-the-badge&logo=streamlit&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge)

## 📋 Sobre o projeto

O **Painel de Recrutamento** organiza uma base de candidatos em Excel para ajudar a equipe a localizar perfis por região e profissão.

### Como funciona na prática

1. Use os filtros de cidade e profissão para selecionar os perfis. Os gráficos mostram quantos candidatos da seleção pertencem a cada grupo.
2. A tabela reúne os dados e as referências de currículo e carteira digital. A seleção pode ser exportada em CSV para revisão.

### Como o projeto é construído

O Streamlit exibe o painel no navegador e o pandas lê e filtra a planilha `candidatos.xlsx`.

## ✨ Funcionalidades

- Visualização de candidatos por cidade e profissão
- Filtros dinâmicos (cidade, profissão)
- Listagem com acesso rápido aos links de currículo e carteira digital
- Exportação de listas filtradas em CSV
- Leitura dos dados diretamente de uma planilha Excel (`candidatos.xlsx`)

## 🗂️ Estrutura do projeto

```text
recrutamento-dashboard/
├── app.py            # Dashboard Streamlit com filtros, gráficos e exportação em CSV
├── candidatos.xlsx   # Planilha de entrada usada pelo painel
├── requirements.txt  # Dependências do dashboard
├── .devcontainer/    # Configuração do ambiente de desenvolvimento
└── README.md         # Documentação do projeto
```

## 🚀 Como executar

1. Instale as dependências:
   ```bash
   pip install streamlit pandas openpyxl
   ```
2. Execute o dashboard:
   ```bash
   streamlit run app.py
   ```
3. O dashboard abrirá automaticamente no navegador (http://localhost:8501).

## Como atualizar os dados

- Os dados dos candidatos estão na planilha `candidatos.xlsx`. Basta editar a planilha para atualizar ou adicionar novos candidatos.

## Manutenção

- Para atualizar dependências, edite o arquivo `requirements.txt` (se existir)
 e rode `pip install -r requirements.txt`.
- Recomenda-se manter o Python atualizado.

## Orientação rápida para equipe

- Utilize os filtros na barra lateral para segmentar os candidatos.
- Clique nos links para acessar currículo ou carteira digital.
- Exporte listas filtradas usando o botão "Exportar lista filtrada (CSV)".
- Para atualizar ou adicionar candidatos, edite a planilha Excel.

---

Dúvidas ou sugestões? Entre em contato com o responsável pelo projeto.

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
