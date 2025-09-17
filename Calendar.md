#include<stdio.h>
#include<stdlib.h>
#include<string.h>

struct CalendarDay
{
    char dayName[20];
    int  date;
    char activity[100];
};
void create(struct CalendarDay*calendar,int numDays)
{
    for(int i=0;i<numDays;i++)
  {
    printf("Enter day name for day %d:",i+1);
    scanf("%s",calendar[i].dayName);
    calendar[i].date=i+1;
    printf("Enter activity for day %d:",i+1);
    scanf("%s",calendar[i].activity);
  }
}
void read(struct CalendarDay*calendar,int numDays)
{
    printf("Reading calendar date:\n");
    create(calendar,numDays);
}
void display(struct CalendarDay*calendar,int numDays)
{
     printf("Calendar Details:\n");
     for(int i=0;i<numDays;i++)
        {
            printf("Day:%s, Date:%d, Activity:%s\n",calendar[i].dayName,calendar[i].date,calendar[i].activity);
        }
}
int main()
{
    int numDays = 7;
    struct CalendarDay calendar[numDays];
    read(calendar,numDays);
    display(calendar,numDays);
    return 0;
}# Simple-Calendar-Program
develop a program in c to create a simple calendar 
