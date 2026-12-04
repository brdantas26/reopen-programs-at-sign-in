# Reopen Programs at Sign-in

Mod para o [Windhawk](https://windhawk.net) que reabre, no próximo login, os programas que estavam abertos antes de desligar ou reiniciar o Windows.

**Publicado no catálogo oficial do Windhawk**, após revisão no repositório [ramensoftware/windhawk-mods](https://github.com/ramensoftware/windhawk-mods):

- [PR #5975](https://github.com/ramensoftware/windhawk-mods/pull/5975): versão 2.0.0 (mod novo)
- [PR #6142](https://github.com/ramensoftware/windhawk-mods/pull/6142): versão 2.0.1 (correções)

## Como funciona

1. Enquanto o mod está ativo, anota a cada 20 segundos os programas com janela aberta.
2. Em um login novo (até 10 minutos), espera 15 segundos e reabre um programa a cada 2 segundos.
3. Pula programas que já estão abertos, programas de administrador e componentes do Windows.

Funciona com programas Win32 e apps da Microsoft Store. Cada conta do Windows tem a sua própria lista.

## Tecnologias

- C++ e Win32 API (`EnumWindows`, `CreateProcessW`, DWM, LSA)
- Windhawk, no modelo *tool mod* (processo auxiliar separado do Explorer)
- GitHub: pull requests, revisão de código e verificação automática de compilação

## Problemas resolvidos durante o desenvolvimento

| Problema | Causa | Solução |
|---|---|---|
| Nada reabria após reiniciar | A anotação feita no desligamento sobrescrevia a lista boa | Não anotar enquanto o Windows está desligando |
| Falha no Windhawk portátil | O armazenamento perdia as quebras de linha da lista | Trocar o separador. A pista veio do log: 415 caracteres, a soma exata dos nomes sem as quebras |
| Programas pulados indevidamente | "Já está aberto" olhava processos, inclusive os em segundo plano | Comparar janelas |
| Apps da Store ignorados | A janela pertence ao `ApplicationFrameHost` | Ler a janela interna e reabrir pelo identificador do app |
| Dados compartilhados entre contas | O armazenamento do mod vale para o PC inteiro | Separar os dados pelo identificador do usuário |

## Limitações conhecidas

- Reabre os programas, não os documentos ou abas.
- Programas abertos como administrador não são reabertos.
- Programas cuja janela pertence a um processo auxiliar (como o Steam) podem não voltar como estavam.
- O app Configurações do Windows pode ser reaberto indevidamente.
- Posição e tamanho das janelas não são restaurados.

## Instalação

No Windhawk, abra **Explorar**, procure **Reopen Programs at Sign-in** e instale.

## Outras contribuições

- [tozmoz/FMLibreEditor #272](https://github.com/tozmoz/FMLibreEditor/pull/272): tradução para português do Brasil (pt-BR), aceita no projeto.

## Autoria

Projeto de Bruno Lima ([@brdantas26](https://github.com/brdantas26)), desenvolvido **com assistência de IA (Claude)**. O código foi escrito pela IA. Defini os requisitos, compilei e testei no meu computador, coletei os logs que levaram ao diagnóstico dos problemas e conduzi a publicação no repositório oficial.

O trecho de inicialização do *tool mod* é o código padrão da [wiki do Windhawk](https://github.com/ramensoftware/windhawk/wiki/Mods-as-tools:-Running-mods-in-a-dedicated-process).

## Licença

[MIT](LICENSE)
