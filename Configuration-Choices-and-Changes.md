### Why Ubuntu 14.04 LTS:
We picked Ubuntu 14.04 since it is one of the most supported Linux operating systems and will be mostly up to date. Upgrading to the newest LTS should be simple with little to no extra effort.

### Why Postfix 2.11.0 and config changes:
We used Postfix 2.11.0 because it is the current stable of Postfix of SMPT. Also it seemed like it was the better choice because of the available resources for development because before this project we had no knowledge of any other SMPT service. The basic default choice of "Internet Site" and follow the instructions. The /etc/postfix/master.cf file will need to be edited to make the program work.`-o content_filter=huddlemail:` needs to be added under 
`smtp      inet  n       -       -       -       -       smtpd` so your code config should look like this

    smtp      inet  n       -       -       -       -       smtpd
    -o content_filter=huddlemail:`

also at the end of the file add

    huddlemail unix -     n       n       -       -       pipe
    flags=Xhq user=HuddleMail argv=/usr/bin/ruby /home/mail/HuddleMail/scripts/encrypte$

also the main.cf file in postfix needs to be changed. Add

    luser_relay = HuddleMail@huddlemail.xyz

### Why SQLite3.8.2:
We used SQLite3.8.2 because it is the current stable of SQLite. SQLite was used because it allowed for easy development and backup since the entire DB is stored in one file which also increase speed. Any DB should work with our program but changes need to be made if users wish to change.

### Why Passenger 5.0.26:
We used Passenger 5.0.26 because it is the current stable of Passenger. Passenger was used since it was the most updated and maintained ROR production web-server and the easy of integration to Apache.

### Why Apache 2.4.7
We used Apache 2.4.7 because it is the current stable of Apache. Apache 2.4.7 was used since this is the last version of Apache that Ubuntu supported with apt-get. Apache was also picked because of the previous experience with Apache. To make the site use SSL we created a ssl and non ssl .conf file and added 

    Redirect permanent / https://huddlemail.xyz
to the non-ssl.conf file

### Why Ruby 2.3
We used Ruby 2.3 because it is a recent enough version of Ruby. And was a requirement for the project by our customer. 

### Why Rails 4.2.5.1
We used Rails 4.2.5.1 because it is the current stable of Rails and was a requirement for the project by our customer.

### Why Node.js 5.6
We used Node.js 5.6 because it is the one that Ruby on Rails uses and therefore would be compatible.

### Why GnuPG 1.4.16
We used GnuPG 1.4.16 because it was adequate for our needs and we already were using it so we did not need to get a more advanced version. Also it was what was included in apt-get.

### Why Haveged 1.9.1
[This page explains why we use Haveged.](https://github.com/HuddleMail/HuddleMail/wiki/Creating-encryption-keys-on-a-headless-server-and-entropy)
In essence, it generates a strong enough random number to be used to create the pgp keys.