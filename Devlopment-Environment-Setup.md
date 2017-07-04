1. Git-clone the source code from below url
https://github.com/sumitshrm/billingsystem.git

3. create database named 'billingsystem' in mysql.

4. execute below scripts

INSERT INTO `log_user_role` (`id`, `role_name`, `version`) VALUES

 
(1, 'USER_ROLE', NULL), 

(2, 'ADMIN_ROLE', NULL); 

INSERT INTO `log_user` (`id`, `enabled`, `password`, `username`, `version`) VALUES

(1, '', 'admin', 'admin', NULL),

(2, '', 'user', 'user', 6); 

INSERT INTO `log_user_roles` (`log_user`, `roles`) VALUES

(2, 1),

(1, 2);

INSERT INTO `config` (`id`, `version`, `cell_name`, `value`) VALUES

(1, NULL, 'T_URL', 'http://localhost:8081/billingsystem/'),

(2, NULL, 'T_EXCELGATEWAY_URL', 'http://localhost:8081/billingsystem/excelgateway'); 

INSERT INTO `template` (`id`, `content`, `content_type`, `description`, `file_size`, `name`, `type`, `url`, `version`) VALUES
(1, {file}, '', 'ITEMS', 100, 'ITEMS', 'ITEMS', NULL, NULL);
INSERT INTO `template` (`id`, `content`, `content_type`, `description`, `file_size`, `name`, `type`, `url`, `version`) VALUES
(2, {file}, '', 'billforms', 0, 'Billforms', 'BILLFORMS', NULL, NULL);


5. Import project as maven-project into eclipse

6. Set JRE to 1.7 in eclipse

    go to windows-->Preferences-->Installed JRE--> add and select JDK 7

7. Create Run-Configuration in eclipse

    Run As..--> Run Configurations --> Double click on 'Maven Build'

    Set 'Name' = any name

    Set 'Base directory' = select project 'billingsystem'

    Set 'Goals' = -e clean tomcat:run -Dmaven.tomcat.port=8081

Click on 'Environment' tab

    Click on new

    Set 'Name' = OPENSHIFT_DATA_DIR

    Set 'Value' (as per your directory) = D:\personel\SUM-InfoTech\DATA

Click on 'Run'

Application should run on port number 8001


