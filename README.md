# Algoritmo de Huffman

Implementação em C de um compressor e descompressor de arquivos sem perdas utilizando a codificação de Huffman.

## Compilação

```bash
gcc huffman_final.c -o huffman
```

## Uso

```bash
./huffman [OPERAÇÃO] [ARQUIVO_ENTRADA] [ARQUIVO_SAÍDA]
```

### Operações
- `-c`: Compacta o arquivo de entrada (o arquivo de saída deve usar a extensão `.huf`).
- `-d`: Descompacta um arquivo `.huf` para o arquivo de saída informado.

### Exemplos

```bash
# Compactar
./huffman -c entrada.txt saida.huf

# Descompactar
./huffman -d saida.huf restaurado.txt
```