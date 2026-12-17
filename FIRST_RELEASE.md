# Publicar a primeira versão do RoomPrompt

O repositório já está preparado, mas ainda não existe uma GitHub Release. O atualizador do SketchUp consulta a API de Releases, portanto o manifesto sozinho não inicia o download.

## Publicação inicial (uma única vez)

1. Abra a página **Releases**: https://github.com/caiogama0994-hash/RoomPrompt-Updates/releases
2. Clique em **Draft a new release**.
3. Use a tag `v2.9.0` e escolha a branch `main).
4. Título: `RoomPrompt 2.9.0 — One-Click Studio`.
5. Anexe o arquivo `RoomPrompt_2.9.0_OneClick_Studio.rbz` fornecido junto com esta entrega.
6. Marque como release estável (não marque pre-release) e publique.

Após publicar:
- O workflow **Validate RoomPrompt release** será executado.
- O workflow valida o RBZ, calcula SHA-256 e atualiza `latest.json`.
- A página de Releases passa a fornecer o pacote para o RoomPrompt Updater.

## Configurar o RoomPrompt 2.9.0 instalado

No painel RoomPrompt, abra **Como funciona → Atualizações automáticas** e informe:

`caiogama0994-hash/RoomPrompt-Updates`

Salve e clique em **Verificar atualização**.

## Próximas versões

Para cada nova versão, basta criar uma nova GitHub Release com tag semântica (por exemplo, `v2.9.1`) e anexar exatamente um arquivo chamado `RoomPrompt*.rbz`. O workflow atualiza o manifesto após a publicação.

## Segurança e manutenção

- Não coloque chaves API de Magnific, OpenAI ou Google neste repositório.
- Mantenha código-fonte proprietário em repositório privado.
- Publique apenas pacotes RBZ de produção.
- O atualizador exige confirmação do usuário para instalar e recomenda reiniciar o SketchUp após a instalação.
