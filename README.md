# VScode12
taxrate = 0.2  # Taxa de imposto

def Tax(Price): return Price * taxrate  # Função para cálculo de impostos

def sum_prices (a,b,c,d): return a+b+c+d  # Uma função para resumir preços, que soma todos os preços fornecidos

total = sum_prices(100,200,300,400)
tax = Tax(total)
FinalPrice = total+tax
print ("Final price is", FinalPrice)

def calc_points(a, b, c):
  total = a+b+c
  return total

def sort_students():
  harry = 20
  hermione = 25
  ron = 18
  draco = 30
  gryffindor = calc_points(harry, hermione, ron)
  slytherin = calc_points(draco, 0, 0)
  print("Pontos da Grifinória: ", gryffindor)
  print("Pontos da Sonserina: ", slytherin)
  
sort_students()
