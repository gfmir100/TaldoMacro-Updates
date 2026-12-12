# Histórico de versões

## 2.2.0 — 12/12/2026

### Funções adicionadas

- **Atualizações e licenças separadas do código:** o app agora consulta o
  repositório público `TaldoMacro-Updates` para atualizações e para a lista de
  licenças revogadas. O código-fonte fica no repositório privado.
- **Migração automática:** quem já tinha o endereço antigo no `TaldoMacro.ini`
  passa a usar o novo repositório sem precisar configurar nada.

### Bugs corrigidos

- A verificação de atualizações e a revogação de licenças deixam de depender do
  repositório de código (que agora é privado).
- A consulta da lista de revogação ignora o cache do GitHub, aplicando
  revogações e liberações na hora.

### Como atualizar

1. Baixe o `TaldoMacro.exe`.
2. Feche o app antigo e substitua o executável.
3. Abra o app e use **Atualizações → Verificar agora**.

---

## 2.1.0 — 12/12/2026

### Funções adicionadas

- **Teclado Virtual (OSK):** cliques nas teclas do `osk.exe` viram teclas reais
  na reprodução; não é preciso manter o OSK aberto.
- **Barra de tarefas:** botão próprio com ícone e nome do app, com opção de
  fechar a janela.
- **Gerenciador de licenças:** emissão, listagem, validação e revogação pelo
  computador.
- **Guia de licenças:** passo a passo de emissão, entrega e revogação.

### Bugs corrigidos

- **F1–F12 não são mais gravadas**, nem pelo teclado físico nem pelo OSK,
  evitando conflito com os atalhos do app.
- Cliques no Teclado Virtual não são mais gravados como clique de mouse.

### Como atualizar

1. Baixe o `TaldoMacro.exe`.
2. Feche o app antigo e substitua o executável.
3. Abra o app e use **Atualizações → Verificar agora**.

---

## 2.0.1 — 11/12/2026

### Bugs corrigidos

- A verificação de revogação passou a usar a **API de conteúdo do GitHub**, que
  devolve a lista atualizada; o endereço anterior podia servir uma versão em
  cache por alguns minutos.
- Lista de revogação limpa (licença de teste removida).

### Funções adicionadas

- Nenhuma função nova nesta versão (correção da verificação de revogação).

---

## 2.0.0 — 11/12/2026

### Funções adicionadas

- Nova identidade: **Taldo Macro**, com novo ícone e nome do produto.
- **Licenciamento** por chave assinada (RSA-2048/SHA-256), com validade padrão
  de 30 dias e ativação por código.
- Tela **Licença...** para ativar, renovar e ver os dados da licença.
- **Proteção anti-engenharia-reversa:** bloqueio local ao detectar depurador ou
  ferramentas de análise, mostrando o ID da licença para revogação.
- Emissão e revogação de licenças pelo **GitHub Actions**.

### Bugs corrigidos

- Nome do produto, do executável e ícone padronizados.
- Links e verificador de atualizações apontando para o repositório correto
  (`gfmir100/TaldoMacro`).

---

## 1.0.1 — 11/12/2026

### Bugs corrigidos

- O endereço padrão do repositório de atualizações passou a vir preenchido,
  evitando erro de configuração no primeiro uso.

### Funções adicionadas

- Nenhuma função nova nesta versão (correção de configuração).

---

## 1.0.0 — 11/12/2026

### Funções adicionadas

- Primeira versão pública (como **TinyTaskPro**): gravação e reprodução de
  mouse e teclado com tempos.
- Velocidades de 0,5x a 8x e valor personalizado.
- Pausa e continua no meio da reprodução.
- Detecção de imagem com captura por **F9**.
- Atalhos globais e parada de emergência (**Pause** / **Scroll Lock**).
- Exportação para EXE autônomo.
- Verificador de atualizações pelo GitHub Releases.

### Bugs corrigidos

- Versão inicial; sem correções registradas.
