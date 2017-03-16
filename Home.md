Gerando Modulos com L5 Modular

`php artisan make:module name [--no-migration] [--no-translation]`

app/<br>
    └── Modules/<br>
        └── FooBar/<br>
            ├── Controllers/<br>
            │   └── FooBarController.php<br>
            ├── Models/<br>
            │   └── FooBar.php<br>
            ├── Views/<br>
            │   └── index.blade.php<br>
            ├── Translations/<br>
            │   └── en/<br>
            │       └── example.php<br>
            ├── routes<br>
            │   ├── api.php<br>
            │   └── web.php<br>
            └── helper.php<br>

