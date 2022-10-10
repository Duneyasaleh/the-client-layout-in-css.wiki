# Development Lifecycle

## Analyseren
### Ik heb fdnd-task/the-client-layout-in-css repository geforkt naar mijn eigen GitHub account;)
### Ik ben begon met tweede onderwerp want die lijkt mij de logisch om te bouwen 💯 

## Ontwerpen
werken met grid erea betekent de body delen op je eigen manier invullen en dat had ik geprobeerd in mijn breakdown schets duidelijk te laat zien.

dit was mijn eerste schetsen het was niet echt duidelijk volgens de feedback van suus dat ik beter als opnieuwe maken en dat heb ik t wel gedaan :) 
![image](https://user-images.githubusercontent.com/54691201/194289054-983420da-d59f-4876-ba42-8544f90fc782.png)
![image](https://user-images.githubusercontent.com/54691201/194289102-84d72af2-1352-4e9c-95f5-ca8a7cfdf3c3.png)

tweede versie van mijn schetsen 👍

![image](https://user-images.githubusercontent.com/54691201/194848836-9de6a1fe-d55a-46ba-b78e-197a11cc7dd2.png)
![image](https://user-images.githubusercontent.com/54691201/194848874-a5fad93c-97e6-4e7f-83e5-dad75a3a5a11.png)

 


## Bouwen
Ik heb het grid definieert met de volgende CSS:
- header { grid-area: NAME; }
- grid-template-areas
- grid-gap: 10px;
`   header { grid-area: header; }
        nav { grid-area: menu; }
        main { grid-area: main; }
        footer { grid-area: footer; }
body{
        display: grid;
        grid-template-areas:
        ' . .   header header header  . .  '
        ' .  .   menu menu menu  .  .   '
        ' . .   main main main  . .  '
        ' . .  main main main  . .  '
        ' . .   footer footer footer  . .  ';
        grid-gap: 10px;
        padding: 10px;
        }
`

ik heb eigelijk niet per elke lay-out en comment gepusht, ik wist wel hoe werkt grid en ik had t snel gedaan, ik kwan
## Testen

ik heb met suus getest en blijkbaar ik heb basic layout 2x gemaakt en 7 niet en de online link klopt niet echt ;) 







