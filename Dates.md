# Working with Dates, TimeZone
The class Date represents a specific instant in time, with millisecond precision. The Date class of java.util package implements Serializable, Cloneable, and Comparable interfaces. It provides constructors and methods to deal with date and time with java.
## Constructors

* Date(): Creates date object representing current date and time.
* Date(long milliseconds) : Creates a date object for the given milliseconds since January 1, 1970, 00:00:00 GMT.
* Date(int year, int month, int date)
* Date(int year, int month, int date, int hrs, int min)
* Date(int year, int month, int date, int hrs, int min, int sec)
* Date(String s)
## Important Methods:
* boolean after(Date date): Tests if current date is after the given date.
* boolean before(Date date): Tests if current date is before the given date.
* int compareTo(Date date): Compares current date with given date. Returns 0 if the argument Date is equal to the Date; a value less than 0 if the Date is before the Date argument; and a value greater than 0 if the Date is after the Date argument.
* long getTime(): Returns the number of milliseconds since January 1, 1970, 00:00:00 GMT represented by this Date object.
* void setTime(long time): Changes the current date and time to given time.
## Timezone:
A time zone is a region of the earth where the same standard time is used. Each time zone is described by an identifier and usually has the format region/city (Asia/Tokyo) and an offset from Greenwich/UTC time. For example, the offset for Tokyo is +09:00.

The Date-Time API provides two classes for specifying a time zone or an offset:
* ZoneId specifies a time zone identifier and provides rules for converting between an Instant and a LocalDateTime.
* ZoneOffset specifies a time zone offset from Greenwich/UTC time.


# Date Parsing, Conversion
Before Java 8, the Java date and time mechanism were provided by the old APIs of java.util.Date, java.util.Calendar, and java.util.TimeZone classes, which we sometimes still need to work with.
```
import java.text.ParseException;  
import java.text.SimpleDateFormat;  
import java.util.Date;  
public class SimpleDateFormatExample3 {  
public static void main(String[] args) {  
    SimpleDateFormat formatter = new SimpleDateFormat("dd/MM/yyyy");  
    try {  
        Date date = formatter.parse("31/03/2015");  
        System.out.println("Date is: "+date);  
    } catch (ParseException e) {e.printStackTrace();}  
  }  
}  
```
