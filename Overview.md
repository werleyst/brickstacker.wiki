Welcome to the brickstacker wiki!

This project is a brick stacking game designed for use with an Arduino Uno, Arduino Mega, Adafruit 32x32 LED Matrix, and Adafruit “Music Maker” shield. The purpose of the game is to stack the blocks as high as you can without missing. The game will go on forever, until you miss.

Each block is 4 pixels tall. The game starts with a block that is 16 pixels wide, which can be placed anywhere. After the first block, the player must place the next block directly above the previous one; each pixel that is not above a previously stacked block will “fall” to the ground, and the every block above it will have that many less pixels. As this happens, the game becomes increasingly hard to play.

The way it is currently set up, there are 20 difficulty levels; level 21 and above continue on the same difficulty as level 20. Level 20 was the highest speed the matrix could go before it was impossible to decipher where the block is. We wanted the game to reach this level relatively quickly, so we decided to make it a linear difficulty scale from 1-20. In our testing, most people tend to fail between levels 15-20. The highest score we have recorded is 28. This game is designed to be a quick arcade game, but if one wanted to extend the average game play, the difficulty can be altered to allow players to reach higher levels.
