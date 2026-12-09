Contributeurs au projet : Maxime FONCHY (propriétaire du repo), Hugo LOISON (collaborateur), Quentin GAILLARD (collaborateur)


# holbertonschool-printf

Travail collaboratif dans le cadre d'un apprentissage sur la fonction printf.
Ce projet en trinôme consiste à recoder de zéro notre propre version de la fonction printf de la bibliothèque standard C, nommée _printf.

Règles et contraintes techniques imposées :
Dépôt et travail en équipe : Un seul dépôt GitHub partagé (holbertonschool-printf) développé à trois à l'aide de branches Git et de Pull Requests.
Style Betty : Respect strict de la norme Betty (maximum 5 fonctions par fichier, 40 lignes maximum par fonction, aucune variable globale, fins de lignes en LF).

Compilation : 
Compilation sans aucun avertissement sous Ubuntu 20.04/22.04 LTS avec gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format *.c.
Fonctions autorisées uniquement : write, malloc, free, va_start, va_arg, va_end et va_copy. 

Toutes les fonctions standards (printf, putchar, strlen, etc.) sont strictement interdites.

Architecture : Conception modulaire reposant sur un fichier d'en-tête central (main.h), une structure (struct) et des pointeurs sur fonctions pour associer chaque spécificateur de format à sa fonction dédiée.



QUE FAIT PRINTF ?

La fonction printf est une fonction variadique qui formate et affiche du texte sur la sortie standard (stdout). Elle parcourt la chaîne format caractère par caractère de gauche à droite : les caractères normaux sont envoyés directement à l'écran via write, tandis que le symbole % indique qu'un spécificateur de format suit (%c, %s, %%, %d, %i). Pour chaque spécificateur rencontré, elle récupère l'argument variable correspondant grâce aux macros de stdarg.h (va_start, va_arg, va_end) et le convertit en caractères affichables. Enfin, elle retourne le nombre total de caractères imprimés, ou -1 en cas d'erreur (comme une chaîne format nulle ou un % isolé en fin de chaîne), et affiche (null) si une chaîne nulle est passée à %s.



## Contraintes essentielles du projet printf

L'objectif du projet est de **recréer le fonctionnement de `printf` sans utiliser les fonctions de la bibliothèque standard C qui feraient le travail à notre place.**

Nous devons donc développer nous-même les mécanismes d'affichage, de conversion et de manipulation des chaînes.



### 1. Les fonctions interdites

| Catégorie | Fonctions interdites | Pourquoi ? |
|---|---|---|
| Affichage formaté | `printf`, `fprintf`, `sprintf`, `snprintf`, `vprintf` | Nous devons créer notre propre système de formatage et de conversion. |
| Affichage standard | `putchar`, `puts`, `fputs`, `fwrite` | Nous devons développer notre propre `_putchar`, en utilisant `write`. |
| Manipulation de chaînes | `strlen`, `strcpy`, `strncpy`, `strcat`, `strcmp`, `strchr` | Nous devons parcourir et manipuler les chaînes avec nos propres boucles. |
| Conversion de nombres | `itoa`, `atoi`, `strtol` | Nous devons coder nous-même les conversions entre nombres et chaînes. |
| Manipulation mémoire | `memset`, `memcpy`, `calloc`, `realloc` | Nous ne devons pas utiliser ces fonctions. |



### 2. DIRECTIVES ET OBJECTIFS DE L'ENONCE

- **Affichage d'un caractère :** créer `_putchar` avec `write(1, &c, 1)`. (Copié des précédents exercices !)
- **Affichage d'une chaîne :** parcourir les caractères jusqu'à `'\0'`.
- **Longueur d'une chaîne :** compter les caractères avec une boucle.
- **Affichage d'un entier :** créer une fonction comme `print_int`.
- **Affichage d'un entier non signé :** créer `print_unsigned_rec`.
- **Conversion numérique :** utiliser nos propres opérations arithmétiques pour extraire les chiffres d'un nombre.



### 3. Les fonctions autorisées sous condition

| Fonction | Utilisation |
|---|---|
| `malloc` | Autorisée si besoin d'allouer un buffer dynamique. |
| `free` | Autorisée pour libérer la mémoire précédemment allouée. |








VERSION TRADUITE EN ANGLAIS

Project contributors: Maxime FONCHY (repo owner), Hugo LOISON (contributor), Quentin GAILLARD (contributor)


# holbertonschool-printf

Collaborative project as part of a learning module on the printf function.
This three-person team project involves rewriting from scratch our own version of the printf function from the C standard library, named _printf.

Rules and technical constraints:
Repository and teamwork: A single shared GitHub repository (holbertonschool-printf) developed collaboratively by the three of us using Git branches and pull requests.
Betty style: Strict adherence to the Betty standard (maximum of 5 functions per file, maximum of 40 lines per function, no global variables, line endings in LF).

Compilation:
Compilation without any warnings on Ubuntu 20.04/22.04 LTS using `gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format *.c`.
Only the following functions are allowed: `write`, `malloc`, `free`, `va_start`, `va_arg`, `va_end`, and `va_copy`.

All standard functions (printf, putchar, strlen, etc.) are strictly prohibited.

Architecture: Modular design based on a central header file (main.h), a structure (struct), and function pointers to associate each format specifier with its dedicated function.



WHAT DOES PRINTF DO?

The printf function is a variadic function that formats and displays text on standard output (stdout). It traverses the format string character by character from left to right: normal characters are sent directly to the screen via `write`, while the % symbol indicates that a format specifier follows (%c, %s, %%, %d, %i). For each specifier encountered, it retrieves the corresponding variable argument using the macros from `stdarg.h` (`va_start`, `va_arg`, `va_end`) and converts it to printable characters. Finally, it returns the total number of characters printed, or -1 in case of an error (such as a null-terminated string or a lone % at the end of the string), and prints (null) if a null-terminated string is passed to %s.



## Key Constraints of the printf Project

The goal of the project is to **recreate the functionality of `printf` without using the functions from the C standard library that would do the work for us.**

We must therefore develop the mechanisms for displaying, converting, and manipulating strings ourselves.



### 1. Prohibited Functions

| Category | Prohibited Functions | Why? |
|---|---|---|
| Formatted output | `printf`, `fprintf`, `sprintf`, `snprintf`, `vprintf` | We must create our own formatting and conversion system. |
| Standard output | `putchar`, `puts`, `fputs`, `fwrite` | We must develop our own `_putchar`, using `write`. |
| String manipulation | `strlen`, `strcpy`, `strncpy`, `strcat`, `strcmp`, `strchr` | We must iterate through and manipulate strings using our own loops. |
| Number conversion | `itoa`, `atoi`, `strtol` | We must code the conversions ourselves.

Finally, it returns the total number of characters printed, or -1 in case of an error (such as a null-formatted string or a standalone % at the end of the string), and displays (null) if a null string is passed to %s.



## Essential Constraints of the printf Project

The goal of the project is to **recreate the behavior of `printf` without using functions from the C standard library that would do the work for us.**

We must therefore develop the mechanisms for displaying, converting, and manipulating strings ourselves.



### 1. Prohibited Functions

| Category | Prohibited Functions | Why? |
|---|---|---|
| Formatted Output | `printf`, `fprintf`, `sprintf`, `snprintf`, `vprintf` | We must create our own formatting and conversion system. |
| Standard output | `putchar`, `puts`, `fputs`, `fwrite` | We must implement our own `_putchar` using `write`. |
| String manipulation | `strlen`, `strcpy`, `strncpy`, `strcat`, `strcmp`, `strchr` | We must iterate over and manipulate strings using our own loops. |
| Number conversion | `itoa`, `atoi`, `strtol` | We must code the conversions between numbers and strings ourselves. |
| Memory manipulation | `memset`, `memcpy`, `calloc`, `realloc` | We must not use these functions. |



### 2. INSTRUCTIONS AND OBJECTIVES OF THE ASSIGNMENT

- **Displaying a character:** implement `_putchar` using `write(1, &c, 1)`. (Copied from previous exercises!)
- **Displaying a string  :** Iterate through the characters until `‘\0’`.
- **String length:** Count the characters using a loop.
- **Printing an integer:** Create a function such as `print_int`.
- **Printing an unsigned integer:** Create `print_unsigned_rec`.
- **Numeric conversion:** Use our own arithmetic operations to extract the digits from a number.



### 3. Functions Permitted Under Certain Conditions

| Function | Usage |
|---|---|
| `malloc` | Allowed if you need to allocate a dynamic buffer. |
| `free` | Allowed to free previously allocated memory. | 










