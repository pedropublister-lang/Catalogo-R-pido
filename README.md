# Catalogo-R-pido
Montar um simplificador de catálogos 
 Estrutura de Pastas
/lib
  /models
    produto.dart
    categoria.dart
  /screens
    home_screen.dart
    produto_detalhe.dart
    favoritos_screen.dart
    sincronizacao_screen.dart
  /services
    db_service.dart
    api_service.dart
  /widgets
    card_produto.dart
    barra_busca.dart
  main.dart

2. Arquivo principal – main.dart
import 'package:flutter/material.dart';
import 'screens/home_screen.dart';

void main() {
  runApp(AppCatalogos());
}

class AppCatalogos extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Grupo Casa Móveis',
      theme: ThemeData(
        primaryColor: Colors.black,
        colorScheme: ColorScheme.fromSwatch().copyWith(secondary: Color(0xFFC9A23F)),
        fontFamily: 'Montserrat',
      ),
      home: HomeScreen(),
      debugShowCheckedModeBanner: false,
    );
  }
}

3. Modelo de Produto – produto.dart
class Produto {
  final String id;
  final String nome;
  final String codigo;
  final String categoria;
  final String descricao;
  final double preco;
  final String imagemUrl;
  final String coresDisponiveis;
  final String material;
  final String dimensoes;

  Produto({
    required this.id,
    required this.nome,
    required this.codigo,
    required this.categoria,
    required this.descricao,
    required this.preco,
    required this.imagemUrl,
    required this.coresDisponiveis,
    required this.material,
    required this.dimensoes,
  });

  factory Produto.fromMap(Map<String, dynamic> map) {
    return Produto(
      id: map['id'],
      nome: map['nome'],
      codigo: map['codigo'],
      categoria: map['categoria'],
      descricao: map['descricao'],
      preco: map['preco'],
      imagemUrl: map['imagem_url'],
      coresDisponiveis: map['cores_disponiveis'],
      material: map['material'],
      dimensoes: map['dimensoes'],
    );
  }

  Map<String, dynamic> toMap() {
    return {
      'id': id,
      'nome': nome,
      'codigo': codigo,
      'categoria': categoria,
      'descricao': descricao,
      'preco': preco,
      'imagem_url': imagemUrl,
      'cores_disponiveis': coresDisponiveis,
      'material': material,
      'dimensoes': dimensoes,
    };
  }
}

4. Tela Inicial – home_screen.dart
import 'package:flutter/material.dart';
import '../widgets/card_produto.dart';
import '../widgets/barra_busca.dart';

class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      appBar: AppBar(
        title: Text('Catálogo de Produtos', style: TextStyle(color: Color(0xFFC9A23F))),
        backgroundColor: Colors.black,
      ),
      body: Column(
        children: [
          BarraBusca(),
          Expanded(
            child: GridView.builder(
              padding: EdgeInsets.all(10),
              gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 2,
                childAspectRatio: 0.75,
                crossAxisSpacing: 10,
                mainAxisSpacing: 10,
              ),
              itemCount: 10,
              itemBuilder: (context, index) {
                return CardProduto(
                  nome: 'Produto $index',
                  preco: 199.99,
                  imagemUrl: 'https://via.placeholder.com/150',
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}

5. Widget de Produto – card_produto.dart
import 'package:flutter/material.dart';

class CardProduto extends StatelessWidget {
  final String nome;
  final double preco;
  final String imagemUrl;

  CardProduto({required this.nome, required this.preco, required this.imagemUrl});

  @override
  Widget build(BuildContext context) {
    return Card(
      color: Colors.grey[900],
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(10)),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Expanded(
            child: Image.network(imagemUrl, fit: BoxFit.cover, width: double.infinity),
          ),
          Padding(
            padding: const EdgeInsets.all(8.0),
            child: Text(nome, style: TextStyle(color: Colors.white, fontWeight: FontWeight.bold)),
          ),
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 8.0),
            child: Text('R\$ ${preco.toStringAsFixed(2)}', style: TextStyle(color: Color(0xFFC9A23F))),
          ),
        ],
      ),
    );
  }
}

6. Barra de Busca – barra_busca.dart
import 'package:flutter/material.dart';

class BarraBusca extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(10.0),
      child: TextField(
        style: TextStyle(color: Colors.white),
        decoration: InputDecoration(
          hintText: 'Buscar produto...',
          hintStyle: TextStyle(color: Colors.white54),
          prefixIcon: Icon(Icons.search, color: Color(0xFFC9A23F)),
          filled: true,
          fillColor: Colors.grey[850],
          border: OutlineInputBorder(
            borderRadius: BorderRadius.circular(10),
            borderSide: BorderSide.none,
          ),
        ),
      ),
    );
  }
}

7. Serviço de Banco Local – db_service.dart
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';
import '../models/produto.dart';

class DBService {
  static Database? _db;

  Future<Database> get database async {
    if (_db != null) return _db!;
    _db = await initDB();
    return _db!;
  }

  Future<Database> initDB() async {
    final path = join(await getDatabasesPath(), 'catalogo.db');
    return await openDatabase(
      path,
      version: 1,
      onCreate: (db, version) async {
        await db.execute('''
          CREATE TABLE produtos(
            id TEXT PRIMARY KEY,
            nome TEXT,
            codigo TEXT,
            categoria TEXT,
            descricao TEXT,
            preco REAL,
            imagem_url TEXT,
            cores_disponiveis TEXT,
            material TEXT,
            dimensoes TEXT
          )
        ''');
      },
    );
  }

  Future<void> inserirProduto(Produto produto) async {
    final db = await database;
    await db.insert('produtos', produto.toMap(), conflictAlgorithm: ConflictAlgorithm.replace);
  }

  Future<List<Produto>> listarProdutos() async {
    final db = await database;
    final List<Map<String, dynamic>> maps = await db.query('produtos');
    return List.generate(maps.length, (i) => Produto.fromMap(maps[i]));
  }
}
