# Controle de Impressora Térmica Elgin (i8 / i9) em C

Trabalho da disciplina de Programação em C: programa de linha de comando que controla uma impressora térmica Elgin (modelos i8 ou i9) pela biblioteca `E1_Impressora01.dll` (64-bits).

## O que o programa faz

- Pede login antes de liberar o menu (3 tentativas).
- Configura e abre a conexão com a impressora (USB, por padrão).
- Imprime texto, QR Code, código de barras e XMLs do SAT (cupom e cancelamento).
- Abre a gaveta de dinheiro e emite sinais sonoros.
- Bloqueia as opções de impressão quando a conexão está fechada, avisando o usuário.
- Confere o retorno de cada comando da impressora e mostra mensagem de sucesso ou erro.

## Estrutura do projeto

```
projeto/
├── main.c                    # código-fonte (único arquivo editado)
├── E1_Impressora01.dll       # DLL da Elgin (x64 utilizada para desenvolver, ver a sua)
├── XMLSAT.xml                # XML de teste para impressão de cupom
├── CANC_SAT.xml              # XML de teste para cancelamento SAT
└── README.md
```

## Requisitos

- Windows
- Compilador GCC (MinGW) instalado e acessível pelo terminal. Para testar, abra o terminal integrado do VSCode (*Terminal → New Terminal*) e rode `gcc --version`. Se aparecer "não reconhecido", o MinGW não está no PATH.
- Extensão *C/C++* da Microsoft (opcional, para destaque de sintaxe e autocompletar)
- Impressora Elgin i8 ou i9 conectada via USB

## Escolhendo a DLL (32 ou 64 bits)

A DLL precisa ter a mesma arquitetura do compilador. No terminal do VSCode, rode:

```
gcc -dumpmachine
```

| Resultado | Compilador | DLL a usar |
|---|---|---|
| `x86_64-w64-mingw32` | 64 bits | pasta `x64` |
| `mingw32` ou `i686-w64-mingw32` | 32 bits | pasta `x86` |

Copie a DLL escolhida para a raiz do projeto, ao lado do `main.c`.

## Como compilar e executar

1. Abra a pasta do projeto no VSCode (*File → Open Folder*). Isso garante que o terminal comece na pasta certa.
2. Coloque o `main.c`, a DLL correta e os dois XMLs nessa pasta.
3. Ligue a impressora e conecte o cabo USB.
4. No terminal integrado (`Ctrl + '`), rode:

```
gcc main.c -o impressora.exe
impressora.exe
```

Compile e rode pelo terminal, como acima. O botão ▶ (*Run*) do VSCode pode abrir o programa com outro diretório de trabalho, e aí a DLL e os XMLs não são encontrados.

## Login de teste

- **Usuário:** `admin`
- **Senha:** `1234`

Você tem 3 tentativas. Se errar todas, o programa encerra.

## Opções do menu

| Nº | Opção |
|---|---|
| 1 | Configurar conexão |
| 2 | Abrir conexão |
| 3 | Fechar conexão |
| 4 | Imprimir texto |
| 5 | Imprimir QR Code |
| 6 | Imprimir código de barras |
| 7 | Imprimir XML SAT |
| 8 | Imprimir XML de cancelamento SAT |
| 9 | Abrir gaveta (Elgin) |
| 10 | Abrir gaveta |
| 11 | Sinal sonoro |
| 0 | Sair |

Ordem recomendada de uso: faça o login, escolha **2** (abrir conexão) e depois use as demais opções. Ao sair pela opção **0**, a conexão é fechada automaticamente se ainda estiver aberta.

## Problemas comuns

| Mensagem | Causa provável |
|---|---|
| `Nao foi possivel carregar E1_Impressora01.dll (erro 126)` | DLL fora da raiz do projeto ou pasta de execução errada |
| Erro `193` ao carregar a DLL | DLL com arquitetura (32/64 bits) diferente do compilador |
| `Erro ao abrir conexao` com código negativo | Impressora desligada, cabo solto ou configuração errada (opção 1) |
| `Nao foi possivel ler o XML` | XML fora da pasta de execução |
| Menu aparece, mas a opção não faz nada | Função não chamada no laço da `main` |

## Autores

- Marcus Rogério
- Pedro H. Reis
- Eduardo Bezerra
- Derek Acioly