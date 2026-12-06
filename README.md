https://ideone.com/aafIfo

static mic

#include <graphics.h>
#include <conio.h>

int main()
{
    int gd = DETECT, gm;

    initgraph(&gd, &gm, "");

    // Microphone head
    setcolor(WHITE);
    setfillstyle(SOLID_FILL, LIGHTGRAY);
    fillellipse(320, 150, 45, 60);

    // Microphone grill lines
    setcolor(DARKGRAY);
    line(285, 125, 355, 125);
    line(280, 140, 360, 140);
    line(278, 155, 362, 155);
    line(282, 170, 358, 170);

    // Microphone handle
    setcolor(WHITE);
    setfillstyle(SOLID_FILL, LIGHTGRAY);
    bar(305, 205, 335, 340);
    rectangle(305, 205, 335, 340);

    // Handle bottom
    setfillstyle(SOLID_FILL, DARKGRAY);
    bar(305, 330, 335, 345);

    // Microphone stand
    setcolor(WHITE);
    line(320, 345, 320, 420);

    // Stand base
    line(260, 420, 380, 420);
    line(280, 430, 360, 430);
    line(260, 420, 280, 430);
    line(380, 420, 360, 430);

    getch();
    closegraph();

    return 0;
}
