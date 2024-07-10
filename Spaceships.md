# Spaceships

Here you can find all the spaceships that are available in the game.
You can also see the stats of each spaceship and compare them to each other.

> You can change the spaceship type in the game with some of the power-ups dropped by the enemies.

## Different spaceships

1. [Laser](#laser)
2. [Plazma](#plazma)
3. [Bomber](#bomber)
4. [Devastator](#devastator)

### Laser

![Laser](https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/spaceships/laser.gif)

The Laser spaceship is the default spaceship of the game.  
You will start with this spaceship when you start a game.
He shoots a simple bullet that goes straight and can damage one enemy at a time (or you).

![Laser shot](https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/lasers/laser_blue.png)

Here is its statistics:

| Level                  | 1   | 2   | 3   |
|------------------------|-----|-----|-----|
| Damage                 | 1   | 1   | 1   |
| Reloading time (ms)    | 700 | 600 | 500 |
| Maximum shots on alive | 5   | 6   | 7   |
| Shot speed             | 5   | 10  | 15  |

### Plazma

![Plazma](https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/spaceships/plazma.gif)

The plazma spaceship is a spaceship that shoots a bullet that goes straight and can damage multiple enemies at a time.
The shot is not destroyed when it hits an enemy, it continues its way until it goes out of the screen. But it only
damages each enemy once.

![Plazma shot](https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/lasers/plazma.png)

Here is its statistics:

| Level                  | 1    | 2   | 3   |
|------------------------|------|-----|-----|
| Damage                 | 1    | 1   | 2   |
| Reloading time (ms)    | 1000 | 800 | 600 |
| Maximum shots on alive | 2    | 3   | 3   |
| Shot speed             | 3    | 6   | 9   |

### Bomber

![Bomber](https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/spaceships/bomber.gif)

The Bomber spaceship is a spaceship that shoots a bullet that goes straight and can damage multiple enemies at a time.
When the shot hits an enemy, it explodes and damages all the enemies around the hit enemy.

<img alt="Bomber shot" height="50" src="https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/lasers/bomber.png" width="50"/>

Here is its statistics:

| Level                  | 1    | 2    | 3    |
|------------------------|------|------|------|
| Damage                 | 1    | 1    | 1    |
| Reloading time (ms)    | 2000 | 1500 | 1000 |
| Maximum shots on alive | 1    | 2    | 3    |
| Shot speed             | 2    | 4    | 6    |
| Damage radius          | +    | ++   | +++  |

### Devastator

![Devastator](https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/spaceships/devastator.gif)

The Devastator spaceship is a spaceship that shoots a long bullet that is slow and stay
on the screen for a certain amount of time. Each enemy that touches the bullet will be damaged.

![Devastator shot](https://github.com/Horizon-NTH/SpaceInvaders/blob/master/assets/textures/lasers/devastator.png)

Here is its statistics:

| Level                  | 1    | 2    | 3    |
|------------------------|------|------|------|
| Damage                 | 1    | 1    | 2    |
| Reloading time (ms)    | 4000 | 3500 | 3000 |
| Maximum shots on alive | 1    | 1    | 1    |
| Shot speed             | 1    | 1    | 1    |
| Alive time (ms)        | 1000 | 2000 | 3000 |
