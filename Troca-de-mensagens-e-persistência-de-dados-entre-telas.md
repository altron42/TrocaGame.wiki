A troca de mensagens entre as telas do aplicativo é feita usando a classe `LocalSorage` ao invés de usar os varios métodos `intent.putExtra()` e `intent.getExtra()` ou objetos `Bundle` com todos os dados extras.

A vantagem de usar a classe `LocalStorage` é que ela gerencia a persistência de dados por meio de [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences.html). Assim os valores poderão ser acessados de qualquer tela/activity/fragment sem a necessidade de inseri-los nas chamadas dos intents antes.

É possível adicionar várias tipos de dados extras para persistência. Por exemplo: `String`, `int`, `long`, `double`, e até mesmo objetos inteiros independente da classe. Através dos métodos `addToStorage()`, cada um aceitando dois parâmetros: o nome da chave e o valor do dado.

Por exemplo, ao adicionar um nova dado para persistência, como um objeto da classe `Usuario` para guardar os atributos do usuário logado por todo o app, usa-se uma chave constante para identifiar os dados desse objeto.

```java
public static final String ACTIVE_USER = "tk.trocagame.ACTIVE_USER";
```
Essa constante é declarada dentro da própria classe `LocalStorage`. Adicione mais constantes para identificar cada dado que precisar ser salvo usando `LocalStorage`.

## Exemplo de uso

### Adicionar ao storage

Adicionar um objeto da classe `Usuario` ao storage.

```java
Usuario usuario = new Usuario();
LocalStorage.getInstance(this).addToStorage(LocalStorage.ACTIVE_USER, usuario);
```
O método `getInstance(Context)` fornece ao contrutor de `LocalStorage` o contexto do app. O método `addToStorage(Chave, Objeto)` recebe a constante `Chave` que identifica o dado para persistência. Neste exemplo o dado é um objeto de `Usuario`.

### Pegar do storage

Existem alguns metodos `get` em `LocalStorage`, cada metodo retorna um tipo de dado e recebe como parâmetro a constante da chave que identifica o dado.

Por exemplo, para retornar o objeto de `Usuario` sob a chave `ACTIVE_USER` do exemplo anterior, usar o método `getObject`:

```java
Usuario usuario = LocalStorage.getInstance(this).getObject(LocalStorage.ACTIVE_USER, Usuario.class);
```

Os outros métodos `get` disponiveis são: `getString()`, `getInt()`, `getLong()`, `getBoolean()` e `getDouble()`. Para esses métodos basta passar como parâmetro a chave estática que identifica o dado. Apenas o método `getObject(Chave, Classe)` tem dois parâmetros: a chave e a classe do objeto que vai ser retornado, como no exemplo acima.

## Contexto

Atenção quando for usar `LocalStorage` em fragment. Como observado, é preciso passar o contexto para o construtor de `LocalStorage`, feito por meio do método estático `getInstance()`. Em uma activity basta usar `this`.

```java
LocalStorage.getInstance(this)
```

Em um fragment, para pegar o contexto é preciso usar o método 'getContext()` do layout do fragment. Então fica assim:

```java
LocalStorage.getInstance(rootView.getContext())
```

Sendo que `rootView` é o view usado para inflar o layout do fragment.