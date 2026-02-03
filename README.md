# 1. Configuração Inicial do Laravel

Primeiro, você precisa instalar o Laravel. Certifique-se de que você tem o Composer instalado em sua máquina. Execute os seguintes comandos:

```bash
composer create-project --prefer-dist laravel/laravel receitas-api
cd receitas-api
```

# 2. Configuração do Banco de Dados

No arquivo `.env`, configure a conexão com seu banco de dados:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nome_do_banco
DB_USERNAME=usuario
DB_PASSWORD=senha
```

# 3. Criação das Migrations e Models

Você precisará de modelos para `User`, `Recipe`, `Like`, e outras entidades. Crie as migrations necessárias:

```bash
php artisan make:model Recipe -m
php artisan make:model Like -m
```

No arquivo de migração para `recipes`, você pode definir a estrutura da tabela:

```php
Schema::create('recipes', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->string('title');
    $table->text('ingredients');
    $table->text('instructions');
    $table->timestamps();
});
```

E para `likes`:

```php
Schema::create('likes', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('recipe_id')->constrained()->onDelete('cascade');
    $table->timestamps();
});
```

# 4. Autenticação de Usuário

Use a funcionalidade de autenticação padrão do Laravel. Para isso, execute:

```bash
composer require laravel/ui
php artisan ui vue --auth
npm install && npm run dev
```

# 5. Criar Controladores para Manipulação de Dados

Crie controladores para gerenciar as receitas e interações dos usuários:

```bash
php artisan make:controller RecipeController
php artisan make:controller UserController
```

No `RecipeController`, implemente métodos para criar, editar, visualizar e excluir receitas. Exemplo:

```php
public function store(Request $request) {
    $recipe = Recipe::create($request->all());
    return response()->json($recipe, 201);
}
```

# 6. Routes

No arquivo `routes/api.php`, adicione suas rotas da API:

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/recipes', [RecipeController::class, 'store']);
    Route::get('/recipes', [RecipeController::class, 'index']);
    Route::get('/recipes/{id}', [RecipeController::class, 'show']);
    Route::put('/recipes/{id}', [RecipeController::class, 'update']);
    Route::delete('/recipes/{id}', [RecipeController::class, 'destroy']);
});
```

# 7. Interações (Likes e Dislikes)

No `LikeController`, você pode implementar a lógica para gerenciar os likes:

```php
public function like(Request $request, $recipeId) {
    $like = Like::create([
        'user_id' => $request->user()->id,
        'recipe_id' => $recipeId,
    ]);
    return response()->json($like, 201);
}
```

# 8. Relatórios e Envio de E-mail

Instale a biblioteca do Laravel para envio de e-mails (se necessário) e crie uma função para gerar relatórios e enviá-los:

```bash
composer require laravel/ui
```

Crie um `ReportController` e implemente a lógica para gerar o relatório e enviar via E-mail.

# 9. Teste a API

Use ferramentas como Postman para testar todos os endpoints da sua API.

# 10. Documentação da API

Considere usar o [Laravel Swagger](https://github.com/DarkaOnLine/L5-Swagger) para documentar sua API, o que pode facilitar o entendimento e uso por terceiros.

# Conclusão

Esses passos fornecem um guia básico para você começar a desenvolver sua API de gerenciamento de receitas usando Laravel. À medida que avança, você pode querer implementar funcionalidades adicionais, como autenticação mais robusta, validação de dados, etc. 
