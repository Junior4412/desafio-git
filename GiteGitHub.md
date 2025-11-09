# 🧠 Guia Básico de Git e GitHub

## 📌 O que é Git?
**Git** é um sistema de controle de versão distribuído.  
Ele permite que você acompanhe o histórico de alterações dos seus arquivos e colabore com outras pessoas em projetos de software.

---

## ☁️ O que é GitHub?
**GitHub** é uma plataforma que hospeda repositórios Git na nuvem.  
Ele serve para compartilhar, versionar e colaborar em projetos.

---

## ⚙️ Configuração Inicial

Configure o nome e e-mail (usados para identificar seus commits):

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"
```

Ver suas configurações:
```bash
git config --list
```

---

## 📁 Criar ou Clonar um Repositório

Criar um repositório local:
```bash
git init
```

Clonar um repositório existente do GitHub:
```bash
git clone https://github.com/usuario/repositorio.git
```

---

## 📄 Trabalhando com Arquivos

Ver o status dos arquivos:
```bash
git status
```

Adicionar um arquivo específico:
```bash
git add arquivo.txt
```

Adicionar todos os arquivos modificados:
```bash
git add .
```

Remover arquivo do controle do Git:
```bash
git rm arquivo.txt
```

---

## 💬 Fazer Commits

Salvar alterações no histórico local:
```bash
git commit -m "Mensagem do commit"
```

Atalho para adicionar **e** commitar de uma vez:
```bash
git commit -am "Mensagem"
```

Ver histórico de commits:
```bash
git log
```

Histórico resumido:
```bash
git log --oneline
```

---

## 🌿 Trabalhando com Branches

Listar branches:
```bash
git branch
```

Criar uma nova branch:
```bash
git branch nome-da-branch
```

Trocar de branch:
```bash
git checkout nome-da-branch
```

Criar e mudar direto:
```bash
git checkout -b nome-da-branch
```

Mesclar uma branch na principal:
```bash
git merge nome-da-branch
```

Deletar uma branch:
```bash
git branch -d nome-da-branch
```

---

## ☁️ Conexão com o GitHub

Conectar um repositório local a um remoto:
```bash
git remote add origin https://github.com/usuario/repositorio.git
```

Verificar repositórios remotos:
```bash
git remote -v
```

Enviar mudanças para o GitHub:
```bash
git push -u origin main
```

Atualizar seu repositório local com o remoto:
```bash
git pull
```

---

## 🔁 Desfazendo Alterações

Remover arquivo do stage (antes do commit):
```bash
git reset arquivo.txt
```

Desfazer alterações locais (voltar ao último commit):
```bash
git restore arquivo.txt
```

Desfazer último commit (sem perder alterações):
```bash
git reset --soft HEAD~1
```

Desfazer último commit completamente:
```bash
git reset --hard HEAD~1
```

---

## 🚀 Fluxo de Trabalho Básico (Git Workflow)

1. **Criar ou clonar** o repositório  
2. **Editar** arquivos no projeto  
3. **Adicionar** as mudanças  
   ```bash
   git add .
   ```
4. **Fazer commit**  
   ```bash
   git commit -m "Mensagem clara do que foi feito"
   ```
5. **Enviar para o GitHub**  
   ```bash
   git push
   ```

---

## 💡 Dicas Importantes

- Use mensagens de commit **claras e curtas**.  
  Exemplo: `git commit -m "Adiciona seção de comandos básicos ao guia"`
- Sempre rode `git status` antes de commitar.
- `git pull` antes de começar o dia evita conflitos.
- O comando `git log --graph --oneline --decorate --all` mostra o histórico de forma visual.

---

## 🧹 Deletar um Repositório no GitHub

1. Vá em **Settings → Danger Zone**  
2. Clique em **Delete this repository**  
3. Confirme digitando o nome do repositório  

---

## 🧭 Comandos Úteis Extras

Ver diferenças entre versões:
```bash
git diff
```

Mostrar commits recentes em formato gráfico:
```bash
git log --oneline --graph --decorate
```

Renomear branch atual:
```bash
git branch -m novo-nome
```

Baixar branch remota:
```bash
git fetch origin nome-da-branch
```

---

## 🎯 Resumo Visual do Ciclo Git

```
Modificações → git add → git commit → git push → GitHub
```

---

> 📘 **Dica final:** pratique criando repositórios de teste, fazendo commits, branches e pushs — é a melhor forma de aprender Git de verdade.
