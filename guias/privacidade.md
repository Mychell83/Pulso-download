[← Pulso](../README.md) · [Instalação](instalacao.md) · [Ajuda](ajuda.md)

# Privacidade no Pulso Lab 0.16

O aplicativo Android funciona sem cadastro. Esta página explica o que a versão 0.16 guarda no aparelho e o que ela envia ao painel Windows durante o uso.

## Durante o jogo

O celular envia ao painel as posições dos analógicos, o estado dos botões e a intensidade dos gatilhos. Os dois aplicativos também trocam mensagens de pareamento e de medição de latência.

A comunicação com o painel usa uma conexão local WebSocket sem criptografia de transporte. Use uma rede em que você confie. A ancoragem USB também cria uma conexão de rede. Mantenha o acesso ao painel restrito aos seus aparelhos.

## No celular

| Informação | Como o app usa | Como gerenciar |
| --- | --- | --- |
| Perfis de controle | Guarda o nome de cada perfil, a posição dos botões, as cores e a calibração. | Abra **Ajustes → Gerenciar e exportar perfis** para exportar, importar ou excluir perfis. |
| Fundo dos menus | Mantém uma cópia redimensionada da imagem escolhida. A cópia fica fora do backup dos perfis. | Em **Ajustes → Plano de fundo**, toque em **Remover foto → Aplicar**. A imagem original continua na galeria. |
| Computadores recentes | Guarda até cinco endereços e a escolha de favorito. | Na aba **Conexão**, use a estrela para desafixar ou o × para tirar um endereço da lista. |
| Pareamento | Quando o painel permite lembrar o celular, o app pode guardar uma chave de reconexão associada ao endereço do PC. | Para revogar o vínculo, use a opção de esquecer o celular no painel do Windows. Tirar o endereço do histórico só limpa o atalho. |

## Permissões e arquivos

- **Câmera.** O leitor usa a câmera para reconhecer o QR Code do painel. Você também pode conectar digitando o endereço e o PIN.
- **Imagens.** Ao trocar o fundo, o seletor do Android permite escolher uma imagem. O Pulso não solicita acesso amplo à galeria.
- **Vibração.** O app pode pedir uma resposta tátil ao tocar nos controles. O resultado depende do aparelho e dos ajustes do Android.
- **Backup.** O Android permite escolher o destino do arquivo de perfis. Confira os nomes dos perfis antes de compartilhar esse arquivo.

## Suporte público

Os arquivos de instalação e os formulários de suporte ficam no GitHub. Qualquer pessoa pode ler os relatos neste repositório público. Antes de anexar uma captura, oculte o QR Code de pareamento, o PIN, o endereço do PC e fotos pessoais.

[Voltar à ajuda](ajuda.md)
