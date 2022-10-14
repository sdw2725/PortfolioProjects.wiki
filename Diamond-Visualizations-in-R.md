#View first 6 rows
head(diamonds)

#Visualize Diamond Price by Cut
ggplot(data = diamonds, aes(x = carat, y = price, color = cut)) +
  geom_point() +
  facet_wrap(~cut) + 
  labs(title = "Diamond Price by Cut")


![Diamond Price by Cut](https://user-images.githubusercontent.com/111386390/195741668-f3aadc64-83ca-45a2-9d77-2b5dec576c05.png)



#Visualize Diamond Cut & Clarity
ggplot(data=diamonds)+
  geom_bar(mapping=aes(x=cut,fill=clarity)) +
  labs(title = "Diamond Cut & Clarity")


![Diamond Cut   Clarity](https://user-images.githubusercontent.com/111386390/195741609-5b2bb3c7-ddbc-4011-aba5-5a5521218e48.png)


#Visualize Diamond Color & Cut
ggplot(data=diamonds)+
  geom_bar(mapping=aes(x=color,fill=cut))+
  facet_wrap(~cut)+
  labs(title = "Diamond Color & Cut")


![DiamondColorCut](https://user-images.githubusercontent.com/111386390/195741703-67ef081e-8566-4dca-bd7c-4bf789b8b957.png)


