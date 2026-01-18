# 🚀 Guia de Publicação Permanente - Pedreira Mattar

Este guia explica como transformar seu sistema de inspeção em um site permanente acessível de qualquer lugar.

## 📋 Pré-requisitos
1. O arquivo `pedreira-mattar-final.zip` (que você acabou de baixar).
2. Uma conta gratuita no [GitHub](https://github.com/).
3. Uma conta no [Railway](https://railway.app/) ou [Render](https://render.com/).

---

## 🛠️ Passo 1: Preparar o Código
1. Extraia o arquivo ZIP no seu computador.
2. Crie um novo repositório no seu GitHub chamado `pedreira-inspecao`.
3. Suba todos os arquivos da pasta extraída para este repositório.

---

## 🌐 Passo 2: Hospedagem (Recomendado: Railway)
O Railway é ideal porque suporta o banco de dados em arquivos que criamos.

1. Acesse [Railway.app](https://railway.app/) e faça login com seu GitHub.
2. Clique em **"New Project"** > **"Deploy from GitHub repo"**.
3. Selecione o repositório `pedreira-inspecao`.
4. O Railway detectará automaticamente que é um projeto Node.js.
5. **Importante**: Vá em *Settings* -> *Variables* e adicione:
   - `PORT`: `3000`
   - `NODE_ENV`: `production`
6. Clique em **Deploy**.

---

## 🔒 Passo 3: Persistência de Dados
Como usamos arquivos JSON para salvar os desvios, no Railway você deve:
1. Ir na aba **"Volumes"**.
2. Criar um novo Volume chamado `data-volume`.
3. Montar o volume no caminho: `/app/data`.
*Isso garante que seus dados não sumam quando o servidor reiniciar.*

---

## ✨ Funcionalidades Incluídas neste Pacote
- ✅ **Estilo Industrial Brutalista**: Design robusto com bordas de 2px.
- ✅ **Gráficos Coloridos**: Visualização fácil por Área e Responsável.
- ✅ **Assinaturas em PDF**: Campo de assinatura funcional nos relatórios.
- ✅ **Persistência Permanente**: Dados salvos no servidor, não apenas no navegador.
- ✅ **Sistema de Backup**: Cópias de segurança automáticas.

---

## 📞 Suporte Técnico
Caso precise de ajustes futuros, você pode simplesmente editar os arquivos no seu GitHub e o site será atualizado automaticamente!

---
**Desenvolvido por Manus para Pedreira Mattar**
