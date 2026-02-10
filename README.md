# week2

<img width="909" height="636" alt="week2" src="https://github.com/user-attachments/assets/29f36466-a4e4-401f-b646-7164ffbe26fa" />
#can cihan
import random
toplam=0
for i in range(600000):
    ali=random.random()
    veli=random.randint(1, 6)
    if veli==6:
        toplam=toplam+1
    else:
        pass
    print(toplam)

for i in range(10):
    r3=random.rondom()
    print(r3)
    if r3>0.5:
        print(1)
    else:
        print(0)

fb_sayac=0
gs_sayac=0
ber_sayac=0
for i in range(4000):
    z1=random.randit(1,6)
    z2=random.randit(1,6)
    if z1%2==1 and z2% 2==0:
        print('fb')
    elif z1%2==1 and z2%2==1:
        print('gs')
    else:
        print('beraberlik')


