1. Git-clone the source code from below url
https://github.com/sumitshrm/billingsystem.git

3. create database named 'billingsystem' in mysql.

4. execute below scripts

INSERT INTO `log_user_role` (`id`, `role_name`, `version`) VALUES

 
(1, 'USER_ROLE', NULL), 

(2, 'ADMIN_ROLE', NULL); 

INSERT INTO `log_user` (`id`, `enabled`, `password`, `username`, `version`) VALUES

(1, '1', 'admin', 'admin', NULL),

(2, '1', 'user', 'user', 6); 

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

INSERT INTO `managed_document` (`id`, `description`, `file_size`, `url`, `version`, `aggreement`, `log_user`, `type`, `parent`) VALUES
(191, 'my aggreements', 0, NULL, 1, NULL, 2, 2, NULL),
(192, 'my documents', 0, NULL, 1, NULL, 2, 3, NULL),
(193, 'my aggreements', 0, NULL, 1, NULL, 19, 2, NULL),
(194, 'my documents', 0, NULL, 1, NULL, 19, 3, NULL),
(208, 'my aggreements', 0, NULL, 0, NULL, 23, 2, NULL),
(209, 'my documents', 0, NULL, 0, NULL, 23, 3, NULL),
(211, 'my aggreements', 0, NULL, 0, NULL, 24, 2, NULL),
(212, 'my documents', 0, NULL, 0, NULL, 24, 3, NULL),
(231, 'my aggreements', 0, NULL, 0, NULL, 25, 2, NULL),
(232, 'my documents', 0, NULL, 0, NULL, 25, 3, NULL),
(236, 'my aggreements', 0, NULL, 0, NULL, 26, 2, NULL),
(237, 'my documents', 0, NULL, 0, NULL, 26, 3, NULL),
(240, 'my aggreements', 0, NULL, 0, NULL, 27, 2, NULL),
(241, 'my documents', 0, NULL, 0, NULL, 27, 3, NULL),
(248, 'my aggreements', 0, NULL, 0, NULL, 28, 2, NULL),
(249, 'my documents', 0, NULL, 0, NULL, 28, 3, NULL),
(254, 'my aggreements', 0, NULL, 0, NULL, 29, 2, NULL),
(255, 'my documents', 0, NULL, 0, NULL, 29, 3, NULL),
(256, 'my aggreements', 0, NULL, 0, NULL, 30, 2, NULL),
(257, 'my documents', 0, NULL, 0, NULL, 30, 3, NULL),
(259, 'my aggreements', 0, NULL, 0, NULL, 31, 2, NULL),
(260, 'my documents', 0, NULL, 0, NULL, 31, 3, NULL);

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

Reffer below link for local CloudStorage Instance
https://cloud.google.com/appengine/docs/standard/java/tools/using-local-server#The_Development_Console
https://cloud.google.com/appengine/docs/standard/java/tools/using-local-server