Welcome to the dev wiki!

# coding: utf-8

# In[2]:


import cv2
import numpy as np
from matplotlib import pyplot as plt
import glob


# In[76]:


path='/Users/expether/Desktop/temp-dataset/img/'

#img = cv2.imread('/Users/expether/shinkawa/whale/cut_img/2012-K-1-All/120113K/120113K 063.png', -1) 
img = cv2.imread('/Users/expether/Desktop/temp-dataset/img/130218M 009.JPG', -1)

def isWhite(img):
    H_MAX = 0
    H_MIN = 0
    S_MAX = 30
    S_MIN = 0
    V_MAX = 255
    V_MIN = 200
    min_area=500
    
    # HSVに変換
    hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

    # 白のHSV範囲
    lower_white = np.array([H_MIN,S_MIN,V_MIN])
    upper_white = np.array([H_MAX,S_MAX,V_MAX])

    # 白以外にマスク
    mask_white = cv2.inRange(hsv, lower_white, upper_white)
    res_white = cv2.bitwise_and(img,img, mask= mask_white)    

    gray_img=cv2.cvtColor(res_white, cv2.COLOR_BGR2GRAY)

    image, contours, hierarchy = cv2.findContours(gray_img, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE) # 輪郭抽出
    contours.sort(key=cv2.contourArea, reverse=True) # 一番大きい輪郭を抽出
    
    if(len(contours) != 0):
        x,y,w,h = cv2.boundingRect(contours[0])
        img = cv2.rectangle(img,(x,y),(x+w,y+h),(0,255,0),2)
        plt.imshow(res_white),plt.show()
        plt.figure(figsize=(10,10),dpi=100)
        plt.imshow(img), plt.show()
        cv2.imwrite('resultresultresult.jpg', img)
    
    if(len(contours) == 0):
        return False

    # find contours of large enough area
    elif cv2.contourArea(contours[0]) > min_area:
        area = cv2.contourArea(contours[0])
        print(area)
        return True

    else:
        area = cv2.contourArea(contours[0])
        print(area) 
        return False


result = isWhite(img)

if(result):
    print('白 ')

else:
    print('黒 ')

