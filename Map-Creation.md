## How to Use
Simply open a spreadsheet and use the table below to draw your map onto the spreadsheet. Add straights, turns, and a finish line to get started. Walls and runoff can be added as well. Once you are done, export it as a csv and place it in the bitmaps folder in the root directory. Then modify the code in main to have game state always be running, menu state to be none, and modify around 123 to initialize a bitmap with your filename.

## Legend
R - Right

L - Left

B - Bottom

T - Top

BR - Bottom Right

BL - Bottom Left

TR - Top Right

TL - Top Left

B/R - Bottom to Right

B/L - Bottom to Left

T/L - Top to Left

T/R - Top to Right

## Table
| Number | Tile Name |
| ------ | --------- |
| 0      | NULL      |
| 1      | Grass
| 2      | Wall R
| 3      | Wall B
| 4      | Wall L
| 5      | Wall T
| 6      | Wall BR
| 7      | Wall BL
| 8      | Wall TL
| 9      | Wall TR
| 10     | Vertical Straight
| 11     | Horizontal Straight
| 12     | Grid Vertical
| 13     | Grid Horizontal
| 14     | Finish Line Vertical
| 15     | Finish Line Horizontal
| 16     | Turn B/R TL
| 17     | Turn B/R TR
| 18     | Turn B/R BL
| 19     | Turn B/R BR
| 20     | Turn B/L TL
| 21     | Turn B/L TR
| 22     | Turn B/L BL
| 23     | Turn B/L BR
| 24     | Turn T/L TL
| 25     | Turn T/L TR
| 26     | Turn T/L BL
| 27     | Turn T/L BR
| 28     | Turn T/R TL
| 29     | Turn T/R TR
| 30     | Turn T/R BL
| 31     | Turn T/R BR