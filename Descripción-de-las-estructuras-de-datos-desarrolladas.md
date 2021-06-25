# Árbol Binario
El árbol binario se implementa para la funcionalidad del algoritmo Huffman code. Se crea para poder almacenar los nodos que fueron ordenados para codificar los caracteres del archivo .txt. Estos nodos se agregan en el árbol se entran según el orden que tengan en una cola de prioridad tomando en cuenta la frecuencia de cada caracter en el nodo. Además, cada nodo debe tener la posibilidad de tener dos nodos hijos, de aquí es por lo que se vuelve un árbol binario.

Métodos:

```c++
void huffman::createTree() {
    //Creating Huffman Tree with the Min Heap created earlier
    Node *left, *right;
    priority_queue <Node*, vector<Node*>, Compare> tempPQ(minHeap);
    while (tempPQ.size() != 1)
    {
        left = tempPQ.top();
        tempPQ.pop();

        right = tempPQ.top();
        tempPQ.pop();

        root = new Node();
        root->freq = left->freq + right->freq;

        root->left = left;
        root->right = right;
        tempPQ.push(root);
    }
}

void huffman::traverse(Node* r, string str) {
    if (r->left == NULL && r->right == NULL) {
        r->code = str;
        return;
    }

    traverse(r->left, str + '0');
    traverse(r->right, str + '1');
}

void huffman::buildTree(char a_code, string& path) {
    Node* curr = root;
    for (int i = 0; i < path.length(); i++) {
        if (path[i] == '0') {
            if (curr->left == NULL) {
                curr->left = new Node();
            }
            curr = curr->left;
        }
        else if (path[i] == '1') {
            if (curr->right == NULL) {
                curr->right = new Node();
            }
            curr = curr->right;
        }
    }
    curr->data = a_code;
}

void huffman::getTree() {
    inFile.open(inFileName, ios::in | ios::binary);
    //Reading size of MinHeap
    unsigned char size;
    inFile.read(reinterpret_cast<char*>(&size), 1);
    root = new Node();
    //next size * (1 + 16) characters contain (char)data and (string)code[in decimal]
    for(int i = 0; i < size; i++) {
        char aCode;
        unsigned char hCodeC[16];
        inFile.read(&aCode, 1);
        inFile.read(reinterpret_cast<char*>(hCodeC), 16);
        //converting decimal characters into their binary equivalent to obtain code
        string hCodeStr = "";
        for (int i = 0; i < 16; i++) {
            hCodeStr += decToBin(hCodeC[i]);
        }
        //Removing padding by ignoring first (127 - curr->code.length()) '0's and next '1' character
        int j = 0;
        while (hCodeStr[j] == '0') {
            j++;
        }
        hCodeStr = hCodeStr.substr(j+1);
        //Adding node with aCode data and hCodeStr string to the huffman tree
        buildTree(aCode, hCodeStr);
    }
    inFile.close();
}


```

Se utilizó una lista simple enlazada para almacernar los bytes enviados por el ceSearch. La estructura de datos lista es creada por los programadores presentes mientras que la tupla utilizada es una clase del lenguaje C++.

## Lista simplemente enlazada
Esta estructura de datos permite agregar un set de objetos importantes en el programa.
Se implementan los métodos: `insertar(DATO)` para agregar los nodos al final de la lista; `estaVacia()` para corroborar que la lista no esta vacia; `eliminar(DATO)` para eliminar un dato especifico dentro de la lista, `obtenerPos(int)` para obtener el dato en la posicion indicada.

#Clase Lista
```
    Nodo<DATO> * inicio;
    int size = 0;
    // Constructores
    ListaSimple()
    // Metodos
    void insertar(DATO);
    bool estaVacia();
    void eliminar(DATO);
    DATO obtenerPos(int);
```
#Clase nodo
```
    DATO dato;
    Nodo<DATO> * siguiente;

    // Constructores
    Nodo()
    // Metodos
    Nodo(DATO _dato)
    Nodo(DATO _dato, Nodo<DATO> * _siguiente)
    void operator delete(void * p)
    void modif(DATO _dato)
    DATO consulta()
```