# CTF-EITS / GABARITO

## FASE 0 - QR CODE

Após o jogador conseguir localizar a imagem upada no Google Maps e encontrar o QR Code da imagem, ele pode usar a ferramenta que preferir
para tentar lê-lo. A maneira pensada para este desafio foi inspecionar a página e remover alguns elementos do HTML para conseguir ter uma visualização
perfeita, e após isso, conseguir o link através de um escaneio pelo celular. Porém, 
pode haver outras maneiras: o importante é conseguir acesso ao link que contém o desafio.

Tal link direciona para o desafio upado no drive.

## FASE 1 — enigma1.txt

### O que o jogador vê
Uma charada em prosa com três testemunhas que
representam três dados numéricos reais do campus:

- **Testemunha 1** = andares do prédio "Titanic": **3**
- **Testemunha 2** = altura da caixa d'água ("cilindro listrado e
  colorido"): **40 metros**
- **Testemunha 3** = anéis pintados na caixa d'água: **38**

### Cálculo da chave (Vigenère), com T1=3, T2=40, T3=38

- **I.** (T3 + T1) − T2 = (38 + 3) − 40 = **1 → A**
- **II.** (T2 − T3) + 3×T1 = (40 − 38) + 9 = **11 → K**
- **III.** (T2 − T1) − T3 = (40 − 3) − 38 = −1 → negativo → +27 = **26 → Z**
- **IV.** repete a conta II → **11 → K**

**Chave = AKZK**

### Decodificação do bloco final

O bloco de texto no fim do enigma1.txt está em **Base64** (descrito
como "tecido de 64 fios"). Decodificando, obtém-se o texto cifrado
Vigenère:

OEKDIWNKRATSVYROALQOSOUYCORYMKQYSKMNABDCDYMKUPQKGSNKAVSERKCYGSFKNDDOMWDDRYRWUVSSPVHMABOOLYRKNOHCECTLTBZSRWHV

Decifrando com a chave AKZK (Vigenère clássico):

OULTIMOARQUIVOSEABRESEVOCESOMAROSANDARESDONAUFRAGIOAALTURADOGIGANTEEMMETROSMULTIPLICARPELOSANEISESUBTRAIRMIL

Ou seja: *"O último arquivo se abre se você somar os andares do
naufrágio à altura do gigante em metros, multiplicar pelos anéis, e
subtrair mil."*

### Fim da fase 1

O enigma1.txt **não** menciona diretamente o forca.zip, o jogador
precisa perceber, pelo contexto de hospedagem (mesma pasta/repo), que
existe um segundo arquivo a buscar.


## FASE 2 — forca.zip (senha 634)

Senha do zip: **634**

Cálculo: (3 + 40) × 38 − 1000 = 43 × 38 − 1000 = 1634 − 1000 = **634**
(andares + altura da fase 1, × anéis, − 1000 — igual à instrução
decifrada no fim da fase 1).

### Conteúdo: forca.txt

Abre com o trecho sobre a Inconfidência Mineira (ambientação: 
conjurados usavam codinomes e cifras, e foram traídos por um dos
próprios integrantes em troca de perdão (referência a Joaquim
Silvério dos Reis) ).

Em seguida, descreve — sem nomear as cifras — duas camadas
sobrepostas:
- **"O relógio"** = Vigenère (mesma metáfora do enigma1.txt, camada
  externa).
- **"A mesa quadrada de vinte e cinco lugares"** = Playfair (grade
  5×5, camada interna).

A frase *"nem tudo que se desfaz, se desfaz na ordem em que foi
feito"* é a pista de que a ordem de decifragem é inversa à ordem de
cifragem.

### Bloco cifrado (dentro de forca.txt)

UGSNV IZMTT ZWSYQ CFMOM GQJMU MXGKH YUZBY KPBKH
LIMOL ODZFK HDGAE RSZEI VQXIV UVZKI GH

### Chaves usadas
- **Vigenère** (camada externa, aplicada por último na cifragem) —
  chave: TIRADENTES
- **Playfair** (camada interna, aplicada primeiro na cifragem) —
  palavra-chave: MINASGERAIS (grade 5×5, I/J fundidos, padding com X)

### Ordem de decifragem (jogador)
1. Desfazer Vigenère (chave TIRADENTES) no bloco cifrado acima.
2. Desfazer Playfair (palavra-chave MINASGERAIS) no resultado.

### Texto-base revelado

ATRAICAOTEMDATAAULTIMASENHAEODIAEOMESEOANODAFORCADOTIRADENTESEMNUMEROS

("A traição tem data. A última senha é o dia, o mês e o ano da forca
do Tiradentes, em números." os X's que aparecerem entre letras são
apenas preenchimento natural do Playfair, não atrapalham a leitura.)

### Dedução da senha final
Tiradentes foi enforcado em **21 de abril de 1792** (fato histórico: 
Dia de Tiradentes, feriado nacional brasileiro em 21/04).
Concatenando dia+mês+ano: **21041792**.

## FASE 3 — flag.zip (senha 21041792)

Contém flag.txt com a flag literal:

EITS{c1Fr4_D3_V1gEN3Re_&_pl4yf4IR}

## Pretensões
Avaliar o raciocinio lógico e interpretação textual/matemática do jogador, fazendo referência à elementos clássicos eacheanos que NECESSITAM de pesquisas e vivências, além de avaliar conhecimentos básicos sobre alguns algoritmos de criptografia e conversão de base64.
