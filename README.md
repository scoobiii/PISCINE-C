# 🏊 PISCINE C - DOOM EDITION

## Bem-vindo à Piscine C usando DOOM como playground

*Inspirado na metodologia 42 School: aprender fazendo, na marra, sem manuais.*

---

## 📚 ÍNDICE

### MÓDULO 00: Hello Hell
### MÓDULO 01: Ponteiros e Munição  
### MÓDULO 02: Arrays e Mapas
### MÓDULO 03: Strings e Texturas
### MÓDULO 04: Structs e Monstros
### MÓDULO 05: Memory Management - Malloc Hell
### MÓDULO 06: Raycasting Engine
### MÓDULO 07: Game Loop
### RUSH: Build Your Own DOOM

---

## 🔥 MÓDULO 00: HELLO HELL

### Ex00: hello_doom.c

```c
#include <stdio.h>

int main(void)
{
    printf("Welcome to DOOM!\n");
    return (0);
}
```

**Compilar:**
```bash
gcc -Wall -Wextra -Werror hello_doom.c -o doom
./doom
```

**Norminette style (42):**
- Indentação: TAB (não spaces)
- Max 80 colunas
- Max 25 linhas por função
- Sem declarações e atribuições na mesma linha

### Ex01: player_health.c

```c
#include <stdio.h>

int main(void)
{
    int health;
    
    health = 100;
    printf("Player health: %d\n", health);
    health = health - 25;
    printf("Took damage! Health: %d\n", health);
    return (0);
}
```

**Conceitos:**
- Variáveis: `int`, `float`, `char`
- Atribuição: `=`
- Operadores: `+`, `-`, `*`, `/`

### Ex02: weapon_switch.c

```c
#include <stdio.h>

int main(void)
{
    int weapon;
    
    weapon = 1; // 1=pistol, 2=shotgun, 3=chaingun
    
    if (weapon == 1)
        printf("Selected: Pistol\n");
    else if (weapon == 2)
        printf("Selected: Shotgun\n");
    else if (weapon == 3)
        printf("Selected: Chaingun\n");
    else
        printf("No weapon!\n");
    return (0);
}
```

**Conceitos:**
- Condicionais: `if`, `else if`, `else`
- Comparação: `==`, `!=`, `>`, `<`, `>=`, `<=`
- Lógica: `&&`, `||`, `!`

---

## 💥 MÓDULO 01: PONTEIROS E MUNIÇÃO

### Ex00: ammo_pointer.c

```c
#include <stdio.h>

int main(void)
{
    int ammo;
    int *p_ammo;
    
    ammo = 50;
    p_ammo = &ammo;  // p_ammo aponta para ammo
    
    printf("Ammo value: %d\n", ammo);
    printf("Ammo address: %p\n", (void *)&ammo);
    printf("Pointer value: %p\n", (void *)p_ammo);
    printf("Dereferenced: %d\n", *p_ammo);
    
    *p_ammo = 100;  // Modifica ammo através do ponteiro
    printf("New ammo: %d\n", ammo);
    
    return (0);
}
```

**Conceitos fundamentais:**
```
int ammo = 50;     // Variável
int *p;            // Ponteiro (guarda endereço)
p = &ammo;         // & = endereço de
*p = 100;          // * = valor apontado (dereference)

Memória:
┌─────────┬─────────┐
│ ammo    │   50    │ 0x1000
│ p_ammo  │ 0x1000  │ 0x2000
└─────────┴─────────┘
```

### Ex01: shoot.c

```c
#include <stdio.h>

void shoot(int *ammo)
{
    if (*ammo > 0)
    {
        (*ammo)--;
        printf("BANG! Ammo left: %d\n", *ammo);
    }
    else
        printf("Click! Out of ammo!\n");
}

int main(void)
{
    int bullets;
    
    bullets = 8;
    printf("Starting ammo: %d\n", bullets);
    
    shoot(&bullets);
    shoot(&bullets);
    shoot(&bullets);
    
    printf("Final ammo: %d\n", bullets);
    return (0);
}
```

**Por que ponteiros?**
- Funções em C **não modificam** variáveis diretamente
- Passamos **cópia** dos valores
- Com ponteiros, passamos o **endereço** → modificação real

### Ex02: swap_weapons.c

```c
#include <stdio.h>

void swap(int *a, int *b)
{
    int temp;
    
    temp = *a;
    *a = *b;
    *b = temp;
}

int main(void)
{
    int weapon1;
    int weapon2;
    
    weapon1 = 2; // Shotgun
    weapon2 = 3; // Chaingun
    
    printf("Before: w1=%d w2=%d\n", weapon1, weapon2);
    swap(&weapon1, &weapon2);
    printf("After: w1=%d w2=%d\n", weapon1, weapon2);
    
    return (0);
}
```

---

## 🗺️ MÓDULO 02: ARRAYS E MAPAS

### Ex00: map_array.c

```c
#include <stdio.h>

int main(void)
{
    int map[5];
    int i;
    
    // 0=vazio, 1=parede, 2=inimigo
    map[0] = 1;
    map[1] = 0;
    map[2] = 2;
    map[3] = 0;
    map[4] = 1;
    
    i = 0;
    while (i < 5)
    {
        printf("map[%d] = %d\n", i, map[i]);
        i++;
    }
    return (0);
}
```

**Conceitos:**
```c
int map[5];        // Array de 5 inteiros
map[0] = 1;        // Índice começa em 0
map[4]             // Último elemento

Memória contígua:
[1][0][2][0][1]
 0  1  2  3  4  ← índices
```

### Ex01: render_map.c

```c
#include <stdio.h>

void render_map(int *map, int size)
{
    int i;
    
    i = 0;
    while (i < size)
    {
        if (map[i] == 0)
            printf(".");
        else if (map[i] == 1)
            printf("#");
        else if (map[i] == 2)
            printf("E");
        i++;
    }
    printf("\n");
}

int main(void)
{
    int level[10] = {1, 0, 0, 2, 0, 0, 2, 0, 0, 1};
    
    render_map(level, 10);
    return (0);
}
```

**Output:**
```
#..E..E..#
```

### Ex02: map_2d.c

```c
#include <stdio.h>

int main(void)
{
    int map[4][4] = {
        {1, 1, 1, 1},
        {1, 0, 0, 1},
        {1, 0, 2, 1},
        {1, 1, 1, 1}
    };
    int y;
    int x;
    
    y = 0;
    while (y < 4)
    {
        x = 0;
        while (x < 4)
        {
            if (map[y][x] == 1)
                printf("# ");
            else if (map[y][x] == 2)
                printf("E ");
            else
                printf(". ");
            x++;
        }
        printf("\n");
        y++;
    }
    return (0);
}
```

**Output:**
```
# # # # 
# . . # 
# . E # 
# # # # 
```

---

## 🔤 MÓDULO 03: STRINGS E TEXTURAS

### Ex00: weapon_name.c

```c
#include <stdio.h>

int main(void)
{
    char weapon[20];
    
    weapon[0] = 'P';
    weapon[1] = 'i';
    weapon[2] = 's';
    weapon[3] = 't';
    weapon[4] = 'o';
    weapon[5] = 'l';
    weapon[6] = '\0';  // Terminador OBRIGATÓRIO
    
    printf("Weapon: %s\n", weapon);
    return (0);
}
```

**Strings em C:**
```c
char str[] = "Hello";  // [H][e][l][l][o][\0]
char *str = "Hello";   // Ponteiro para literal

String = array de chars terminado em \0
```

### Ex01: ft_strlen.c

```c
#include <stdio.h>

int ft_strlen(char *str)
{
    int i;
    
    i = 0;
    while (str[i] != '\0')
        i++;
    return (i);
}

int main(void)
{
    char *weapon;
    
    weapon = "BFG9000";
    printf("Length: %d\n", ft_strlen(weapon));
    return (0);
}
```

### Ex02: ft_strcpy.c

```c
#include <stdio.h>

char *ft_strcpy(char *dest, char *src)
{
    int i;
    
    i = 0;
    while (src[i] != '\0')
    {
        dest[i] = src[i];
        i++;
    }
    dest[i] = '\0';
    return (dest);
}

int main(void)
{
    char src[] = "Shotgun";
    char dest[50];
    
    ft_strcpy(dest, src);
    printf("Copied: %s\n", dest);
    return (0);
}
```

### Ex03: ft_strcat.c

```c
char *ft_strcat(char *dest, char *src)
{
    int i;
    int j;
    
    i = 0;
    while (dest[i] != '\0')
        i++;
    j = 0;
    while (src[j] != '\0')
    {
        dest[i] = src[j];
        i++;
        j++;
    }
    dest[i] = '\0';
    return (dest);
}
```

---

## 👾 MÓDULO 04: STRUCTS E MONSTROS

### Ex00: player_struct.c

```c
#include <stdio.h>

struct s_player
{
    int health;
    int armor;
    int ammo;
    int x;
    int y;
};

int main(void)
{
    struct s_player player;
    
    player.health = 100;
    player.armor = 0;
    player.ammo = 50;
    player.x = 5;
    player.y = 5;
    
    printf("HP: %d, Armor: %d, Ammo: %d\n", 
           player.health, player.armor, player.ammo);
    printf("Position: (%d, %d)\n", player.x, player.y);
    
    return (0);
}
```

**Typedef para simplificar:**
```c
typedef struct s_player
{
    int health;
    int armor;
    int ammo;
    int x;
    int y;
}   t_player;

int main(void)
{
    t_player player;  // Sem "struct"
    
    player.health = 100;
    return (0);
}
```

### Ex01: enemy.c

```c
#include <stdio.h>

typedef struct s_enemy
{
    char    name[20];
    int     health;
    int     damage;
    int     x;
    int     y;
    int     alive;
}   t_enemy;

void spawn_enemy(t_enemy *enemy, char *name, int x, int y)
{
    int i;
    
    i = 0;
    while (name[i] != '\0')
    {
        enemy->name[i] = name[i];
        i++;
    }
    enemy->name[i] = '\0';
    enemy->health = 50;
    enemy->damage = 10;
    enemy->x = x;
    enemy->y = y;
    enemy->alive = 1;
}

void attack_enemy(t_enemy *enemy, int damage)
{
    if (enemy->alive)
    {
        enemy->health -= damage;
        printf("%s took %d damage! HP: %d\n", 
               enemy->name, damage, enemy->health);
        if (enemy->health <= 0)
        {
            enemy->alive = 0;
            printf("%s killed!\n", enemy->name);
        }
    }
}

int main(void)
{
    t_enemy imp;
    
    spawn_enemy(&imp, "Imp", 10, 10);
    attack_enemy(&imp, 30);
    attack_enemy(&imp, 30);
    
    return (0);
}
```

**Arrow operator:**
```c
t_enemy *ptr = &imp;

ptr->health      // Equivale a: (*ptr).health
ptr->x = 10;     // Acessa membro via ponteiro
```

---

## 🧠 MÓDULO 05: MALLOC HELL

### Ex00: dynamic_array.c

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int *ammo;
    int size;
    int i;
    
    size = 5;
    ammo = (int *)malloc(sizeof(int) * size);
    
    if (ammo == NULL)
    {
        printf("Memory allocation failed!\n");
        return (1);
    }
    
    i = 0;
    while (i < size)
    {
        ammo[i] = i * 10;
        i++;
    }
    
    i = 0;
    while (i < size)
    {
        printf("ammo[%d] = %d\n", i, ammo[i]);
        i++;
    }
    
    free(ammo);  // SEMPRE liberar!
    return (0);
}
```

**Conceitos críticos:**
```c
malloc()   // Aloca memória no heap
free()     // Libera memória
sizeof()   // Tamanho em bytes

Stack vs Heap:
Stack: automática, rápida, limitada
Heap: manual, flexível, ilimitada
```

### Ex01: create_enemies.c

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct s_enemy
{
    int health;
    int x;
    int y;
}   t_enemy;

t_enemy *create_enemy(int x, int y)
{
    t_enemy *enemy;
    
    enemy = (t_enemy *)malloc(sizeof(t_enemy));
    if (enemy == NULL)
        return (NULL);
    
    enemy->health = 50;
    enemy->x = x;
    enemy->y = y;
    
    return (enemy);
}

void destroy_enemy(t_enemy *enemy)
{
    free(enemy);
}

int main(void)
{
    t_enemy *imp;
    t_enemy *demon;
    
    imp = create_enemy(5, 5);
    demon = create_enemy(10, 10);
    
    if (imp && demon)
    {
        printf("Imp at (%d,%d) HP:%d\n", imp->x, imp->y, imp->health);
        printf("Demon at (%d,%d) HP:%d\n", 
               demon->x, demon->y, demon->health);
    }
    
    destroy_enemy(imp);
    destroy_enemy(demon);
    
    return (0);
}
```

### Ex02: array_of_enemies.c

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct s_enemy
{
    char name[20];
    int health;
    int x;
    int y;
}   t_enemy;

t_enemy **create_enemy_list(int count)
{
    t_enemy **enemies;
    int     i;
    
    enemies = (t_enemy **)malloc(sizeof(t_enemy *) * count);
    if (enemies == NULL)
        return (NULL);
    
    i = 0;
    while (i < count)
    {
        enemies[i] = (t_enemy *)malloc(sizeof(t_enemy));
        if (enemies[i] == NULL)
            return (NULL);
        enemies[i]->health = 50;
        enemies[i]->x = i * 5;
        enemies[i]->y = i * 5;
        i++;
    }
    
    return (enemies);
}

void destroy_enemy_list(t_enemy **enemies, int count)
{
    int i;
    
    i = 0;
    while (i < count)
    {
        free(enemies[i]);
        i++;
    }
    free(enemies);
}

int main(void)
{
    t_enemy **horde;
    int     count;
    int     i;
    
    count = 10;
    horde = create_enemy_list(count);
    
    if (horde)
    {
        i = 0;
        while (i < count)
        {
            printf("Enemy %d: HP=%d at (%d,%d)\n", 
                   i, horde[i]->health, horde[i]->x, horde[i]->y);
            i++;
        }
        destroy_enemy_list(horde, count);
    }
    
    return (0);
}
```

**Memory leaks:**
```c
// ERRADO - vazamento de memória
int *ptr = malloc(sizeof(int) * 100);
ptr = malloc(sizeof(int) * 200);  // Perdeu referência ao primeiro!

// CERTO
int *ptr = malloc(sizeof(int) * 100);
free(ptr);
ptr = malloc(sizeof(int) * 200);
free(ptr);
```

---

## 🔦 MÓDULO 06: RAYCASTING ENGINE

### Ex00: simple_raycast.c

```c
#include <stdio.h>
#include <math.h>

typedef struct s_ray
{
    float   angle;
    float   distance;
    int     hit_wall;
}   t_ray;

typedef struct s_player
{
    float   x;
    float   y;
    float   angle;
}   t_player;

void cast_ray(t_player *player, int map[8][8], t_ray *ray)
{
    float   ray_x;
    float   ray_y;
    float   step;
    int     map_x;
    int     map_y;
    
    ray_x = player->x;
    ray_y = player->y;
    step = 0.1;
    ray->distance = 0.0;
    ray->hit_wall = 0;
    
    // Avança o raio até atingir parede
    while (ray->distance < 20.0 && !ray->hit_wall)
    {
        ray_x += cos(ray->angle) * step;
        ray_y += sin(ray->angle) * step;
        ray->distance += step;
        
        map_x = (int)ray_x;
        map_y = (int)ray_y;
        
        // Verifica limites
        if (map_x < 0 || map_x >= 8 || map_y < 0 || map_y >= 8)
            break;
        
        // Verifica parede
        if (map[map_y][map_x] == 1)
            ray->hit_wall = 1;
    }
}

int main(void)
{
    int map[8][8] = {
        {1,1,1,1,1,1,1,1},
        {1,0,0,0,0,0,0,1},
        {1,0,0,0,0,0,0,1},
        {1,0,0,1,1,0,0,1},
        {1,0,0,0,0,0,0,1},
        {1,0,0,0,0,0,0,1},
        {1,0,0,0,0,0,0,1},
        {1,1,1,1,1,1,1,1}
    };
    
    t_player    player;
    t_ray       ray;
    
    player.x = 4.0;
    player.y = 4.0;
    player.angle = 0.0;
    
    ray.angle = player.angle;
    cast_ray(&player, map, &ray);
    
    printf("Ray hit wall at distance: %.2f\n", ray.distance);
    
    return (0);
}
```

**Compile com math:**
```bash
gcc -Wall -Wextra -Werror raycast.c -lm -o raycast
```

### Ex01: fov_rendering.c

```c
#include <stdio.h>
#include <math.h>

#define FOV 60
#define RAYS 60
#define SCREEN_WIDTH 60
#define SCREEN_HEIGHT 20

void render_column(int x, float distance)
{
    int wall_height;
    int start;
    int end;
    int y;
    
    // Quanto mais longe, menor a parede
    wall_height = (int)(SCREEN_HEIGHT / distance);
    
    start = (SCREEN_HEIGHT / 2) - (wall_height / 2);
    end = start + wall_height;
    
    // Renderiza coluna
    y = 0;
    while (y < SCREEN_HEIGHT)
    {
        if (y >= start && y <= end)
        {
            if (distance < 2)
                printf("#");
            else if (distance < 4)
                printf("=");
            else if (distance < 6)
                printf("-");
            else
                printf(".");
        }
        else if (y < SCREEN_HEIGHT / 2)
            printf(" ");  // Céu
        else
            printf("_");  // Chão
        
        if (x == RAYS - 1)
            printf("\n");
        y++;
    }
}

int main(void)
{
    float distances[RAYS] = {
        5, 4, 3, 2, 2, 1, 1, 1, 1, 2, 2, 3, 4, 5, 6, 7,
        8, 9, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 1, 1, 2, 3,
        4, 5, 6, 7, 8, 9, 10, 11, 12, 11, 10, 9, 8, 7, 
        6, 5, 4, 3, 2, 2, 2, 3, 4, 5, 6, 7, 8, 9
    };
    int i;
    
    i = 0;
    while (i < RAYS)
    {
        render_column(i, distances[i]);
        i++;
    }
    
    return (0);
}
```

---

## 🎮 MÓDULO 07: GAME LOOP

### Ex00: game_state.c

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

typedef struct s_game
{
    int     running;
    int     score;
    int     level;
    int     enemies_left;
}   t_game;

void init_game(t_game *game)
{
    game->running = 1;
    game->score = 0;
    game->level = 1;
    game->enemies_left = 5;
}

void update_game(t_game *game)
{
    // Simula morte de inimigo
    if (game->enemies_left > 0)
    {
        game->enemies_left--;
        game->score += 100;
    }
    
    // Próximo nível
    if (game->enemies_left == 0)
    {
        game->level++;
        game->enemies_left = game->level * 5;
        printf("\n=== LEVEL %d ===\n", game->level);
    }
}

void render_game(t_game *game)
{
    printf("\033[2J\033[H");  // Limpa tela (ANSI)
    printf("┌────────────────────────┐\n");
    printf("│ DOOM Clone v1.0        │\n");
    printf("├────────────────────────┤\n");
    printf("│ Level: %d              │\n", game->level);
    printf("│ Score: %d             │\n", game->score);
    printf("│ Enemies: %d            │\n", game->enemies_left);
    printf("└────────────────────────┘\n");
}

int main(void)
{
    t_game game;
    int    frame;
    
    init_game(&game);
    
    frame = 0;
    while (game.running && frame < 30)
    {
        render_game(&game);
        update_game(&game);
        usleep(200000);  // 200ms delay
        frame++;
    }
    
    printf("\nGAME OVER - Final Score: %d\n", game.score);
    return (0);
}
```

---

## 🏁 RUSH: BUILD YOUR OWN DOOM

### Estrutura Final

```
doom_clone/
├── Makefile
├── includes/
│   ├── doom.h
│   └── structs.h
└── srcs/
    ├── main.c
    ├── init.c
    ├── player.c
    ├── enemy.c
    ├── map.c
    ├── raycast.c
    ├── render.c
    └── input.c
```

### doom.h

```c
#ifndef DOOM_H
# define DOOM_H

# include <stdio.h>
# include <stdlib.h>
# include <math.h>
# include <unistd.h>

# define MAP_WIDTH 24
# define MAP_HEIGHT 24
# define SCREEN_WIDTH 80
# define SCREEN_HEIGHT 24
# define FOV 60
# define MAX_ENEMIES 10

typedef struct s_player
{
    float   x;
    float   y;
    float   angle;
    int     health;
    int     ammo;
}   t_player;

typedef struct s_enemy
{
    float   x;
    float   y;
    int     health;
    int     alive;
    char    type;
}   t_enemy;

typedef struct s_game
{
    int         map[MAP_HEIGHT][MAP_WIDTH];
    t_player    player;
    t_enemy     enemies[MAX_ENEMIES];
    int         running;
    int         score;
    int         frame;
}   t_game;

// Funções
void    init_game(t_game *game);
void    game_loop(t_game *game);
void    update_player(t_game *game);
void    update_enemies(t_game *game);
void    render_frame(t_game *game);
void    cast_rays(t_game *game);
void    process_input(t_game *game);

#endif
```

### main.c

```c
#include "doom.h"

int main(void)
{
    t_game game;
    
    init_game(&game);
    printf("Welcome to DOOM Clone!\n");
    printf("Controls: W/A/S/D to move, Q to quit\n");
    sleep(2);
    
    game_loop(&game);
    
    printf("\n\nGAME OVER\n");
    printf("Final Score: %d\n", game.score);
    printf("Frames rendered: %d\n", game.frame);
    
    return (0);
}
```

### Makefile

```makefile
NAME = doom

CC = gcc
CFLAGS = -Wall -Wextra -Werror
LDFLAGS = -lm

SRCS = srcs/main.c \
       srcs/init.c \
       srcs/player.c \
       srcs/enemy.c \
       srcs/map.c \
       srcs/raycast.c \
       srcs/render.c \
       srcs/input.c

OBJS = $(SRCS:.c=.o)

all: $(NAME)

$(NAME): $(OBJS)
	$(CC) $(OBJS) $(LDFLAGS) -o $(NAME)

%.o: %.c
	$(CC) $(CFLAGS) -Iincludes -c $< -o $@

clean:
	rm -f $(OBJS)

fclean: clean
	rm -f $(NAME)

re: fclean all

.PHONY: all clean fclean re
```

---

## 🦀 PARTE FINAL: C vs RUST - LINUS E MICROSOFT ESTÃO ERRADOS?

### A Grande Controvérsia

**Contexto:**
- Linus Torvalds aceitou Rust no kernel Linux (2022)
- Microsoft migra componentes do Windows para Rust
- Debates acalorados na comunidade

### Argumentos PRÓ-RUST

```rust
// Rust previne bugs de memória em compile-time
fn shoot(ammo: &mut i32) {
    if *ammo > 0 {
        *ammo -= 1;
    }
}

// Ownership system:
// - Sem null pointers
// - Sem use-after-free
// - Sem data races
// - Zero-cost abstractions
```

**Vantagens:**
- ✅ Memory safety sem garbage collector
- ✅ Concorrência segura por design
- ✅ Expressividade moderna
- ✅ 70% dos bugs de segurança do Chrome/Windows são memory safety

### Argumentos PRÓ-C

```c
// C é simples, direto, previsível
void shoot(int *ammo)
{
    if (*ammo > 0)
        (*ammo)--;
}

// "Com grande poder vem grande responsabilidade"
```

**Vantagens de C:**
- ✅ Simplicidade absoluta (pequeno, 32 keywords)
- ✅ Controle total sobre hardware
- ✅ ABI estável há 50 anos
- ✅ Compile time extremamente rápido
- ✅ Portabilidade universal
- ✅ Comunidade massiva, código legado imenso
- ✅ Previsibilidade: você sabe exatamente o que cada linha faz

---

## 📊 COMPARAÇÃO TÉCNICA HONESTA

### DOOM Original (1993) - Escrito em C

```c
// doom/r_main.c - Raycasting core
void R_RenderPlayerView(player_t *player)
{
    int     i;
    
    R_ClearClipSegs();
    R_ClearDrawSegs();
    R_ClearPlanes();
    R_ClearSprites();
    
    // Renderiza cada coluna da tela
    for (i = 0; i < SCREENWIDTH; i++)
    {
        R_DrawColumn(i);
    }
}
```

**Estatísticas DOOM:**
- Código: ~36,000 linhas de C
- Compilação: segundos
- Binário: ~2.4 MB
- Roda em: 386 @ 33MHz, 4MB RAM

### DOOM em Rust (Hipotético)

```rust
// doom_rust/src/renderer.rs
pub struct Renderer {
    clip_segs: Vec<ClipSeg>,
    draw_segs: Vec<DrawSeg>,
    planes: Vec<Plane>,
    sprites: Vec<Sprite>,
}

impl Renderer {
    pub fn render_player_view(&mut self, player: &Player) {
        self.clear_all();
        
        for column in 0..SCREEN_WIDTH {
            self.draw_column(column);
        }
    }
    
    fn clear_all(&mut self) {
        self.clip_segs.clear();
        self.draw_segs.clear();
        self.planes.clear();
        self.sprites.clear();
    }
}
```

**Trade-offs:**
- Código: ~50,000 linhas (mais verboso)
- Compilação: minutos (Rust é LENTO para compilar)
- Binário: ~3-4 MB (maior)
- Performance: equivalente ou 5-10% mais rápido
- Segurança: MUITO maior

---

## 🔥 CASOS REAIS DE BUGS

### Bug Clássico em C - Buffer Overflow

```c
// VULNERÁVEL - Heartbleed (OpenSSL)
void process_heartbeat(char *data, int length)
{
    char buffer[1024];
    
    // BUG: não valida 'length'
    memcpy(buffer, data, length);  // ← BOOM se length > 1024
    
    send_response(buffer, length);
}

// Exploit:
// length = 65000 → vaza memória sensível
// Senhas, chaves privadas expostas
```

**Custo:** Milhões de servidores vulneráveis, 2 anos para limpar

### Versão Rust - Impossível Compilar

```rust
// NÃO COMPILA - Rust detecta em compile-time
fn process_heartbeat(data: &[u8], length: usize) {
    let mut buffer = [0u8; 1024];
    
    // ERROR: buffer overflow detected at compile time
    buffer.copy_from_slice(&data[..length]);
    // ^^^^^ ERROR: index out of bounds
}

// Versão correta:
fn process_heartbeat(data: &[u8]) {
    let length = data.len().min(1024);
    let mut buffer = vec![0u8; length];
    buffer.copy_from_slice(&data[..length]); // ✓ Safe
}
```

### Use-After-Free - C

```c
// BUG clássico que Rust previne
t_enemy *enemy = malloc(sizeof(t_enemy));
enemy->health = 100;

free(enemy);

// BUG: usando memória já liberada!
enemy->health = 0;  // ← Undefined behavior
printf("%d\n", enemy->health);  // ← Pode crashar ou pior
```

### Rust - Não Compila

```rust
let mut enemy = Box::new(Enemy { health: 100 });

drop(enemy);  // Libera memória

enemy.health = 0;  // ERROR: borrow of moved value
// ^^^^^ Rust detecta em COMPILE TIME
```

---

## 🧪 EXPERIMENTO: REESCREVER DOOM ORIGINAL

### Projeto Real: doomgeneric

```bash
# Portabilidade do DOOM em C
git clone https://github.com/ozkl/doomgeneric.git

# Roda em:
- Linux framebuffer
- WebAssembly (navegador)
- ESP32 (microcontrolador!)
- Raspberry Pi
- Android
- Switch

# Modificações necessárias: MÍNIMAS
# C é extremamente portável
```

### Ferrugem (Rust DOOM ports existentes)

```bash
# rust-doom (implementação completa)
# Compilação: 5-15 minutos
# Binário: maior
# Vantagem: zero crashes, mais features seguras
```

---

## 💡 VEREDICTO FINAL: LINUS E MICROSOFT ESTÃO...

### ✅ **CERTOS** - Em seus contextos

#### Rust no Kernel Linux

**Por que faz sentido:**
```
1. Novos drivers podem ser em Rust
   - Menos bugs de memória
   - Desenvolvedores modernos preferem
   
2. C legado permanece C
   - 30 milhões de linhas não serão reescritas
   - Interoperabilidade funciona
   
3. Security crítica
   - 70% dos bugs do kernel = memory safety
   - Rust previne isso por design
```

**Críticas válidas:**
- Compile time muito mais lento
- Learning curve íngreme
- Fragmentação do ecossistema

#### Microsoft migrando para Rust

**Por que faz sentido:**
```
1. Windows tem BILHÕES de usuários
   - Um CVE custa milhões
   - Rust previne 70% dos CVEs
   
2. Azure precisa de segurança
   - Código crítico de rede
   - Parsing de dados não confiáveis
   
3. Investimento de longo prazo
   - C não vai a lugar nenhum
   - Rust para código novo crítico
```

---

## 🎯 A VERDADE BRUTAL

### C não vai morrer porque:

1. **Legacy Code**
   - Linux: 30M linhas
   - Windows: 50M linhas
   - Todo microcontrolador
   - Reescrever = impossível economicamente

2. **Simplicidade**
   - Qualquer programador aprende C em semanas
   - Rust leva meses/anos para dominar

3. **Universalidade**
   - C é a "Assembly portável"
   - Toda linguagem interopera com C
   - ABI estável por décadas

4. **Performance previsível**
   - Zero abstrações escondidas
   - Você vê exatamente o assembly gerado

### Rust não vai dominar porque:

1. **Compile time horrível**
   - Kernel Linux em C: ~10 min
   - Em Rust: horas

2. **Complexidade**
   - Lifetimes, borrowing, traits, macros
   - Curva de aprendizado brutal

3. **Ecossistema ainda imaturo**
   - Instabilidade de APIs
   - Menos bibliotecas que C

4. **Interoperabilidade dolorosa**
   - FFI com C funciona, mas é feio
   - Unsafe blocks quebram garantias

---

## 🏆 CONCLUSÃO DEFINITIVA

### Para projetos NOVOS críticos em segurança:

**USE RUST** ✅
- Parsers de rede
- Crypto
- Drivers novos
- Serviços expostos à internet

### Para código legado, embedded, sistemas limitados:

**USE C** ✅
- Kernel existente
- Microcontroladores de 2KB RAM
- Real-time systems
- Código que precisa compilar em 1 segundo

### A resposta correta:

# 🤝 **HÍBRIDO**

```
Kernel Linux:
├── Core (C) - 28M linhas
│   ├── Scheduler
│   ├── Memory management
│   └── VFS
└── Novos drivers (Rust) - 50K linhas
    ├── NVMe driver
    ├── Network drivers
    └── Android Binder
```

**Analogia perfeita:**
- C = Assembly language dos anos 70
- Rust = Tentativa de substituir Assembly
- Resultado: Ambos coexistem

---

## 📚 LIÇÕES DA PISCINE DOOM

### O que você aprendeu:

1. **Ponteiros são poder e perigo**
   ```c
   int *ptr = malloc(sizeof(int));
   // Poder: flexibilidade total
   // Perigo: pode explodir tudo
   ```

2. **Manual memory management é difícil**
   ```c
   // Quantos bugs possíveis aqui?
   t_enemy **enemies = malloc(sizeof(t_enemy*) * 10);
   for (int i = 0; i < 10; i++)
       enemies[i] = malloc(sizeof(t_enemy));
   
   // Esqueceu de free? Leak!
   // Double free? Crash!
   // Use after free? Exploit!
   ```

3. **DOOM funcionou porque:**
   - Programadores EXCEPCIONAIS (John Carmack)
   - Testing extensivo
   - Código relativamente simples
   - Sem internet = menos ataques

### Se você fosse reescrever DOOM hoje:

**Para jogar/hobby:** C é perfeito
- Compila rápido
- Aprende os fundamentos
- Código legível

**Para produção/comercial:** Considere Rust
- Multiplayer online = attack surface
- Mods maliciosos
- Save file parsing
- Network code

---

## 🎓 EXERCÍCIO FINAL

Modifique o DOOM clone para:

1. Adicionar sistema de save/load (FILE I/O)
2. Implementar netcode simples (sockets)
3. Adicionar scripting (interpretar comandos)
4. Fazer leak de memória DE PROPÓSITO e detectar com valgrind

```bash
# Detectar memory leaks
valgrind --leak-check=full ./doom

# Encontrar use-after-free
valgrind --track-origins=yes ./doom

# Em Rust: simplesmente não compila :)
```

---

## 🔚 RESPOSTA DIRETA

### Linus e Microsoft estão errados?

# **NÃO** ❌

**Estão sendo pragmáticos:**

1. **Não estão abandonando C**
   - Código legado permanece
   - C continua suportado
   - Interoperabilidade funciona

2. **Estão adicionando Rust onde faz sentido**
   - Drivers novos
   - Código crítico de segurança
   - Opção, não obrigação

3. **História se repete:**
   - Assembly → C (anos 70)
   - C → C++ (anos 80)
   - C++ → Java/C# (anos 90)
   - Todos coexistem até hoje!

### O futuro:

```
2030:
├── 70% do código: ainda C
├── 20% do código: Rust
├── 10% do código: outras linguagens
└── Resultado: sistemas mais seguros

DOOM original em C?
→ Ainda compila
→ Ainda roda
→ Ainda diverte

É essa durabilidade que torna C especial.
```

---

## 🏁 FIM DA PISCINE

**Você aprendeu C da forma mais difícil e mais divertida:**
- Ponteiros ✅
- Memory management ✅
- Structs ✅
- Raycasting ✅
- Game loops ✅

**Próximo passo:**
- Contribuir para doomgeneric
- Fazer seu próprio motor 3D
- Aprender Rust (com a base de C sólida)

**Lembre-se:**
> "C gives you enough rope to hang yourself.
> Rust won't let you have the rope.
> Both are valid engineering choices."

**Parabéns, você sobreviveu à Piscine DOOM!** 🎮🔥

---

### 📖 Recursos para continuar:

```
Livros:
- K&R "The C Programming Language"
- "Game Engine Black Book: DOOM"

Código:
- github.com/id-Software/DOOM (código original!)
- github.com/ozkl/doomgeneric
- github.com/rust-doom/rust-doom

Documentação:
- linux.die.net/man/ (C POSIX)
- doc.rust-lang.org (Rust Book)
```

**A melhor linguagem é aquela que resolve SEU problema.** 🚀
