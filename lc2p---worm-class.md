# worm class
The worm class is very simple.

### Constructor
```Java
    public Worm(){
        image1 = new GreenfootImage("worm1.png");
        image2 = new GreenfootImage("worm1_1.png");
        setImage(image1);
        counter = 0;
    }
```
The constructor doesn't need an argument because it simply creates 2 images and displays the first one. It also creates a counter and sets it to zero.

### act
```Java
    public void act(){
        counter++;
        switchImage();

    }
```
The act method simply increments the counter by one and then calls the switchImage method.

### switchImage
```Java
    private void switchImage(){
        if (getImage() == image1) {
            if(counter == 15){
                setImage(image2);
                counter = 0;
            }
        }
        else{
            if(counter == 15){
                setImage(image1);
                counter = 0;
            }
        }
    }
```
The switchImage method first checks if the current image is image1. Then if the counter is 15 the image switches and the counter gets restted to zero.

This is really all the worm class does all interaction with it are defined in other classes.