sudo chown -R $USER ~/.ssh
ssh-keygen -tdsa
cat ~/.ssh/id_dsa.pub 
(add to github)

mkdir work
cd work
git clone git@github.com:$GITHUBUSER/jdbc2json.git


google for ms-sql jdbc drivers

tar xf sqljdbc_4.1.5605.100_enu.tar.gz
cd  sqljdbc_4.1/enu

http://stackoverflow.com/questions/6942407/setting-up-maven-dependency-for-sql-server

`mvn install:install-file -Dfile=sqljdbc41.jar -DgroupId=com.microsoft.sqlserver -DartifactId=sqljdbc4 -Dversion=4.1 -Dpackaging=jar

cd
cd work/jdbc2json/

`

cd work/jdbc2json/