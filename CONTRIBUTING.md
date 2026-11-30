# Como contribuir

## 1. Criando um repositório

- Crie o repositório **dentro da organização** (não na sua conta pessoal)
- Alunos: o repositório deve ser **privado**
- Use nomes em minúsculas e com hífen: `turma-2027a-calculadora`, `ti-portal-interno`
- Padrão para alunos: `<turma>-<nome-do-projeto>`
- Todo repositório precisa de um `README.md` explicando o que é o projeto e como rodá-lo

## 2. Fluxo de trabalho

```bash
git checkout -b feature/minha-mudanca   # crie uma branch
# ... faça as alterações ...
git add .
git commit -m "feat: adiciona tela de login"
git push -u origin feature/minha-mudanca
```

Depois abra um **Pull Request** para a branch `main`. Em projetos da TI, a `main` é protegida e precisa de pelo menos uma revisão aprovada.

### Nomes de branch

| Prefixo | Uso |
|---|---|
| `feature/` | Nova funcionalidade |
| `fix/` | Correção de bug |
| `docs/` | Documentação |
| `chore/` | Manutenção e configuração |

### Mensagens de commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/pt-br/): `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.

## 3. Regras de segurança (obrigatórias)

- ❌ **Nunca** coloque senhas, tokens ou chaves no código. Use variáveis de ambiente e um `.env` listado no `.gitignore`
- ❌ **Nunca** coloque dados pessoais reais (CPF, telefone, endereço, fotos de pessoas). Use dados fictícios
- ✅ Se um segredo for publicado por engano, avise a TI **imediatamente**. Apagar o commit não basta, porque o segredo precisa ser trocado

## 4. Revisão de código

- Revise com gentileza e explique o porquê das sugestões
- Prefira perguntas ("O que acha de...?") a ordens
- Aprove só o que você entendeu

## 5. Dúvidas

Veja o [SUPPORT.md](SUPPORT.md).
