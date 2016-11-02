# Working around with images or sprites


# Loading and Playing background and specific sounds

```c

/* 
 * File:   main.c
 * Author: fbesoain
 *
 * Created on 2 de noviembre de 2016, 8:59
 */
#include <stdio.h>
#include <stdlib.h>
#include "utalcanvas.h"
#include "utalcanvas_structures.h"

/*
 * 
 */
int main(int argc, char** argv) {
    
    int gameLoop = 1;
    window_size(1024,780);
    window_coordinates(0,0,10,10);
    
    /*Just adding some images to the grid*/
    create_image(0,0,1,1,"logo.png","logo");
    create_image(5,5,1,1,"logo.png","logo");
    
    show_window();
    
    /*We load the wav files*/
    load_audio_wav_file("Background.wav","background");
    load_audio_wav_file("Pickup_Coin.wav","coin");
    
    /*This will play the file with the tag = background*/
    play_wav_file(-1,"background");
    
    while(gameLoop == 1){
   
       
       
        if(key_pressed() == UTALKEY_1){
            
           /*This will play the file with the tag=coin just once*/
            play_wav_file(0,"coin");
                     
        }
    

        if(key_pressed() == UTALKEY_SPACE){
            gameLoop=0;     
        }
    
    
    }
    

    return (EXIT_SUCCESS);
}

