import pandas as pd
import numpy as np

anime_data = {'name': ['Kakarot', 'Vegeta', 'Sakura', 'Naruto', 'Sasuke', 'Monkey D Luffy', 'Zoro', 'Sanji'],
             'records': ['Internet breaker', 'best partner', 'T r a s h', 'LORD 7', 'Uchiha', 'Pirate king', 'Beast killer', 'Best Cook'],
              'anime': ['Dragon Balls', 'Dragon Balls', 'Naruto Shippuden', 'Naruto Shippuden',' Naruto Shippuden', 'One Piece', 'One Piece', 'One Piece']}

df = pd.DataFrame(anime_data)

df.fillna(999999999999999999999, inplace=False)

print(df)
