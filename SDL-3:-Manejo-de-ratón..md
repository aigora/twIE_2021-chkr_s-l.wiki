´´´c
int x,y;
    x=0;
    y=0;

    bool funciona=true;
    SDL_Event mouse;

    while(funciona)
    {
        int i=0; int k=-1;
        while(SDL_PollEvent(&mouse)!=0)
        {
            switch(mouse.type)
            {
                case SDL_QUIT:
                    funciona = false;
                    break;

                case SDL_MOUSEBUTTONDOWN:
                    x = mouse.button.x;
                    y = mouse.button.y;
                printf("La posición del raton es %i %i",x,y);
                  
                break;
           }
        }
    }
´´´