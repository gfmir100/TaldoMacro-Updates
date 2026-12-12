# Taldo Macro

Gravador e reprodutor de macros para Windows, inspirado no **TinyTask 1.77**,
com detecção de imagem, teclado virtual e licença de 30 dias.

**[⬇ Baixar a versão mais recente](https://github.com/gfmir100/TaldoMacro-Updates/releases/latest)**

---

## Download e instalação

1. Abra a página de **Releases** e baixe o `TaldoMacro.exe`.
2. Salve em uma pasta de sua preferência e execute. É portátil: não precisa
   instalar.
3. Requisitos: **Windows 10/11** (o .NET Framework 4.8 já vem incluído).
4. O app cria o `TaldoMacro.ini` ao lado do EXE para guardar as configurações.

> Feche o app antes de substituir o EXE por uma versão nova.

---

## Ativação da licença

O Taldo Macro exige uma licença de **30 dias**, assinada digitalmente.

1. Na primeira execução, o app abre a tela **Licença**.
2. Cole o **código da licença** recebido (um texto longo, de ~600 caracteres).
3. Clique em **Ativar licença**.
4. A licença fica salva em `%APPDATA%\TaldoMacro\license.key`.

- O código é o próprio conteúdo do arquivo `.key`. Se recebeu um `.key`, abra no
  Bloco de Notas, copie tudo e cole no app.
- Para renovar ou trocar a licença: menu **Licença...**.
- O app verifica **revogação online** ao abrir e guarda um cache para uso
  offline. Sem internet, a licença continua valendo até a data de expiração.

---

## Principais funções

- **Gravação e reprodução** de mouse, teclado, roda do mouse e tempos.
- **Velocidades** de 0,5x a 8x e valor personalizado.
- **Pausa e continua** no meio da reprodução (F8).
- **Detecção de imagem**: F9 marca um clique por imagem; o app procura o alvo
  na tela e clica no lugar certo.
- **Teclado Virtual (OSK)**: cliques nas teclas do `osk.exe` viram teclas reais
  na reprodução, sem precisar manter o OSK aberto.
- **Barra de tarefas** com ícone e nome do app, e opção de fechar.
- **Exportação para EXE** com a gravação embutida.
- **Atualizações** integradas pelo GitHub Releases.
- **Instância única**, DPI aware e sem roubo de foco.

---

## Atalhos padrão

| Ação | Tecla |
|---|---|
| Iniciar / parar gravação | **F12** |
| Reproduzir / pausar / continuar | **F8** |
| Capturar imagem no cursor (durante a gravação) | **F9** |
| Parada de emergência | **Pause** ou **Scroll Lock** |
| Atalhos extras | **Ctrl+Shift+Alt+R** (gravar) e **Ctrl+Shift+Alt+P** (reproduzir) |
| Teclas F1–F12 durante a gravação | **Não são gravadas** (reservadas) |

Os atalhos podem ser trocados no menu (botão direito → **Atalhos**).

---

## Como usar (resumo)

1. Execute o `TaldoMacro.exe`; uma barra compacta aparece.
2. **F12** inicia a gravação.
3. Faça as ações normalmente. Para um clique por imagem, posicione o cursor
   sobre o alvo e pressione **F9** antes do clique.
4. **F12** encerra a gravação.
5. **F8** reproduz; **F8** de novo pausa/continua.
6. **Pause** ou **Scroll Lock** param imediatamente.

> Cliques na própria barra não são gravados e a barra não rouba o foco da
> janela alvo.

---

## Atualizações

- Menu **Atualizações → Verificar agora**.
- Verificação automática ao iniciar (no máximo uma vez a cada 24 h).
- O download abre no navegador; feche o app, substitua o `TaldoMacro.exe` e
  abra de novo.

---

## Arquivos

- `TaldoMacro.ini` — configurações (posição da barra, atalhos, velocidade,
  repetições e opções de imagem).
- `*.mtrec` — gravação do Taldo Macro.
- **Exportar EXE** — gera um executável autônomo com a gravação embutida.

As gravações do TinyTask original (`*.rec`) não são compatíveis.

---

## Limitações e cuidados

- A imagem precisa estar visível na tela (janela não minimizada nem coberta).
- Para controlar aplicativos abertos **como administrador**, execute o Taldo
  Macro também como administrador.
- Jogos com anti-cheat podem bloquear entrada simulada; use por sua conta e
  risco e respeite os termos do jogo.
- Gravações podem conter teclas digitadas (senhas inclusive) e trechos da tela.
  Salve e compartilhe com cuidado.
- Iniciar uma nova gravação substitui a gravação em memória; salve antes se
  precisar dela.

---

## Notas de versão

Veja **[CHANGELOG.md](CHANGELOG.md)**.

---

Feito a partir da engenharia reversa do TinyTask 1.77 (© 2019, tinytask.net),
com código e melhorias próprios.
