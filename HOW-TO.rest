# How to connect to google mysql instance
 _Reference : [click here](https://cloud.google.com/sql/docs/mysql/connect-admin-ip)_
add new connection in PhPMyAdmin 
go to google cloud mysql instance > in overview page scroll down to "Primary IP address" > copy this address
go to C:\xampp\phpMyAdmin > edit config.inc.php file > add authentication type with above ip address.
