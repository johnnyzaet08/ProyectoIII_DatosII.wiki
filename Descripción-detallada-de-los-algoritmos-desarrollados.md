# Huffman Code
El huffman code se utiliza para comprimir y descomprimir los archivos .txt sin pérdida de datos. Fue creado por David A. Huffman mientras era estudiante del MIT. Para este algoritmo de compresión se debe asignar un peso a cada caracter según su frecuencia de aparición. Los caracteres de mayor frecuencia tienen código más corto, mientras que los caracteres de menor frecuencia tienen un código más largo.

```
Procedure Huffman(C):     // C is the set of n characters and related information
n = C.size
Q = priority_queue()
for i = 1 to n
    n = node(C[i])
    Q.push(n)
end for
while Q.size() is not equal to 1
    Z = new node()
    Z.left = x = Q.pop
    Z.right = y = Q.pop
    Z.frequency = x.frequency + y.frequency
    Q.push(Z)
end while
Return Q
```