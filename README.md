# M5-D4
AIM:

Write a program in C to find the largest and smallest word in a string "Saveetha Engineering College"..
PROGRAM:
```
#include <stdio.h>
#include <string.h>
int main()
{
    char a[]="Welcome to Saveetha Engineering College";
    char *word;
    word=strtok(a," ");
    char largest[50], smallest[50];
    strcpy(largest,word);
    strcpy(smallest,word);
    while(word!=NULL)
    {
        if(strlen(word)>strlen(largest))
           strcpy(largest,word);
        if(strlen(word)<strlen(smallest))
           strcpy(smallest,word);
           
        word=strtok(NULL," ");
    }
    printf("The largest word is '%s'\n",largest);
    printf("and the smallest word is '%s'\n",smallest);
    printf("in the string : 'Welcome to Saveetha Engineering College'.");
}
```
OUTPUT:
<img width="987" height="348" alt="image" src="https://github.com/user-attachments/assets/2d4b7c5a-18b8-4699-a441-b823e52d8a5f" />
RESULT:
Thus the code run successfully!
