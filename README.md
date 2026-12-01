# Anom.IA

Anonimizador de documentos para uso seguro de inteligência artificial.

Este repositório serve apenas para distribuir o instalador do Anom.IA para Windows. O código-fonte não é público.

## O que o programa faz

Troca nomes, CPF, CNPJ, endereços, contatos, números de processo e outros dados de identificação por códigos (`[EMPRESA 1]`, `[TERCEIRO 1]`, `[DOC 1]`) antes de você enviar o texto a uma ferramenta de IA. Depois, recoloca os dados reais na resposta.

- Funciona 100% offline: nada sai do seu computador.
- Lê .docx, .xlsx, .txt, .md, .csv e PDF, inclusive escaneado (OCR local em português).
- A revisão do texto antes do envio é obrigatória: nenhuma regra automática identifica tudo.

## Download

Baixe o instalador em [Releases](../../releases). Requer Windows 10 ou 11 (64 bits).

## Códigos de retorno do instalador

O instalador (`AnomIA-Setup.exe`, baseado no Squirrel.Windows) instala o programa para o usuário atual, sem exigir permissão de administrador nem reinicialização. Instalação silenciosa: `AnomIA-Setup.exe --silent`.

| Código | Significado |
|---|---|
| 0 | Instalação concluída com êxito (inclusive quando o programa já estava instalado: ele é atualizado ou reinstalado). |
| Qualquer valor diferente de 0 | A instalação falhou. O registro do erro fica em `%LocalAppData%\SquirrelTemp\SquirrelSetup.log`. |

O instalador não usa códigos específicos para cancelamento, disco cheio, falha de rede ou instalação em andamento.

## Privacidade

O programa não coleta, não transmite e não armazena os seus documentos. Veja a política de privacidade em [ENDEREÇO DA POLÍTICA].

## Licença

© 2026 Marcos Vinicius Martins. Todos os direitos reservados. Programa de uso licenciado; a cópia, a redistribuição, a engenharia reversa e a modificação sem autorização são proibidas.

Contato: marcosvm1994@gmail.com
