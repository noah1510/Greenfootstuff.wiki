# Powerup
The powerup does absolutely nothing except setting an image.

### Variables:
```Java
private int type;
private GreenfootImage image;
```
Each powerup has a type and an image. The type is declared when you initialize the constructor. The image depends on the type of powerup and is also initalized in the constructor

### Types:
*  0 = Speed Up
*  1 = Slow Others
*  2 = Slow Lobster
*  3 = Slow Down
*  4 = Boost others
*  5 = Boost Lobseter

### Constructor:
```Java
    public PowerUp(int kind){
        type = kind;
        switch(type){
            case(0):
            case(4):
                image = new GreenfootImage("apple1.png");
                break;
            case(1):
            case(3):
                image = new GreenfootImage("apple2.png");
                break;
            case(2):
            case(5):
                image = new GreenfootImage("bananas.png");
                break;
            default:
                break;
        }
        setImage(image);
    }
```
The constructor takes the type of the powerup as a parameter. Then depending on the type the image variable is set to that image and the image of the actor is also set to the image(so that you can see the powerup).

### type
```Java
    public int type(){
        return type;
    }
```
The type method simply returns the type, since the type is privte but the only way to differentiate two powerups.