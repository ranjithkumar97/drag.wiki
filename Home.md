#define class for import  it another file
class passenger_tickets:
    def __init__(self, pnr , passenger_name , price,no_of_tickets):  #first declare the parameters
        self.pnr=pnr
        self.passenger_name = passenger_name
        self.price = price
        self.no_of_tickets = no_of_tickets

#using set and get method
    def setpnr(self,pnr):
        self.pnr = pnr
    def getpnr(self):
        return self.pnr
    def setpassenger_name(self,passenger_name):
        self.passenger_name = passenger_name
    def getpassenger_name(self):
        return self.passenger_name
    def setprice(self,price):
        self.price =price
    def getprice(self):
        return self.price
    def setno_of_tickets(self,no_of_tickets):
        self.no_of_tickets =no_of_tickets
    def getno_of_tickets(self):
        return self.no_of_tickets
    def  total_amount(self):
        return self.total_amount()
    def calcbill(self):
        self.totalamount=self.price*self.no_of_tickets



















from validation import example
from passenger_ticket import passenger_tickets
c=passenger_tickets
ab=example()
import sys

while True:
    try:
        print("passenger_ticket Details")
        ab = example()
        print("Enter pnr")
        pnr= ab.number_validation(2)
        print("Enter passenger Name")
        passenger_name = ab.string_validation()
        print("Enter the price")
        price = float(ab.number_validation(2))
        print("Enter the no of tickets")
        no_of_tickets=float(ab.number_validation(2))

    c = passenger_tickets(pnr,passenger_name,price,no_of_tickets)
    c.calcBill()


    except:
        print("Unexpected error:", sys.exc_info()[0])

        print(" pnr:", c.getpnr())
        print("passenger Name:", c.getpassengername())

    print("price:", c.getprice())
    print("no_of_tickets:", c.getno_of_tickets())








class inbetween_station:
    def __init__(self,train_id,trip_id,inbetween_s1,inbetween_s2,station):
        self.train_id=train_id
        self.trip_id=trip_id
        self.inbetweeen_s1=inbetween_s1
        self.inbetween_s2=inbetween_s2
        self.station=station

    def settrain_id(self,train_id):
        self.train_id=train_id
    def gettrain_id(self):
        return self.train_id

    def settrip_id(self, trip_id):
        self.trip_id = trip_id

    def gettrip_id(self):
        return self.trip_id

    def setinbetween_s1(self, inbetween_s1):
        self.inbetweeen_s1 =inbetween_s1

    def getinbetween_s1(self):
        return self.inbetweeen_s1

    def setinbetween_s2(self, inbetween_s2):
        self.inbetweeen_s2 = inbetween_s2

    def getinbetween_s2(self):
        return self.inbetweeen_s2
 def setstation(self, trip_id):
        self.trip_id = trip_id

    def gettrip_id(self):
        return self.trip_id









class trip:
    def __init__(self,train_id,trip_id,trip_date,source,destination):
        self.train_id=train_id
        self.trip_id=trip_id
        self.trip_date=trip_date
        self.source=source
        self.destination=destination

    def settrain_id(self, train_id):
        self.train_id=train_id
    def gettrain_id(self):
        return self.train_id

    def settrip_id(self, trip_id):
        self.trip_id=trip_id
    def gettrip_id(self):
        return self.trip_id

    def settrip_date(self, trip_date):
        self.trip_date=trip_date
    def gettrip_date(self):
        return self.trip_date


    def setsource(self,source):
        self.source=source
    def getsource(self):
        return self.source
    def setdestination(self,destination):
        self.destination=destination
    def getdestination(self):
        return self.destination

print("enter the values from the user")
train_id = input("enter the train_id")
trip_id= input("enter the trip_id")  # user will enter the trip_id
trip_date= input("enter the trip_date")  # user will enter the trip_id

source=input("enter the source")
destination=input("enter the destination")

sc=trip(train_id,trip_id,trip_date,source,destination)

print("The train_id is", sc.gettrain_id())
print("The trip_id", sc.gettrip_id())

print("The trip_date is", sc.gettrip_date())
print("the source is" ,sc.getsource())
print("the destination is" ,sc.getdestination())





from validation import example #import from example class for check the validation
b=example()
class station:
    def __init__(self,source_station,destination_station,source_id,destination_id):
        self.source_station = source_station
        self.destination_station = destination_station
        self.source_id = source_id
        self.destination_id = destination_id

#using set and get method
    def setsource_station(self, source_station):
        self.source_station = source_station


    def getsource_station(self):
        return self.source_station


    def setdestination_station(self, destination_station):
        self.destination_station = destination_station


    def getdestination_station(self):
        return self.destination_station


    def setsource_id(self, source_id):
        self.train_type = source_id


    def getsource_id(self):
        return self.source_id


    def setdestination_id(self, destination_id):
        self.destination_id = destination_id


    def getdestination_id(self):
        return self.destination_id

#user will enter the values
source_station=input("enter the source_station")
destination_station=input("enter the destination_station")
source_id=input("enter the source_id")
destination_id=input("enter the destination_id")

#print those values from the user to view
print("source_station is",b.name_validation(source_station))
print("destination is ",destination_station)
print("source_station is",source_id)
print("destination_station is ",destination_id)




#define class for import  it another file
class train:
    def __init__(self, train_id , train_name , train_type):  #first declare the parameters
        self.train_id = train_id
        self.train_name = train_name
        self.train_type = train_type

#using set and get method
    def settrain_id(self,train_id):
        self.train_id = train_id
    def gettrain_id(self):
        return self.train_id
    def settrain_name(self,train_name):
        self.train_name = train_name
    def gettrain_name(self):
        return self.train_name
    def settrain_type(self,train_type):
        self.train_type = train_type
    def gettrain_type(self):
        return self.train_type

from train_info import train #import from train class
from validation import example

a=example() #create one object for using example class
print("enter the values you want")
train_id = int(input("enter the train_id")) #user will set the input
train_name = (input("enter the train_name"))
train_type = (input("enter the train_type"))


tr=train(train_id,train_name,train_type) #calling from train class and functions using tr object
print("train_id is", tr.gettrain_id())
print("train_name is",a.name_validation(train_name)) #using validation function checking the str or not
print("train_type is", tr.gettrain_type())
#print(train_name,train_type,train_id ,sep='\n')
























