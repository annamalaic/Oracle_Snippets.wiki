Redshift
--------
1. PG_TABLE_DEF - system table contains information about all the tables in the cluster
2. COPY command is to load large amount of data efficiently
3. CANCEL <<PID>>; - to cancel the current runnig query
4. To get the PID of the current running query
--
SELECT pid,
       trim(user_name), starttime, substring(query,1,20)
  FROM stv_recents
 WHERE status = 'Running';
--
TRUNCATE TABLE REUSE STORAGE;
--
-- Create table
CREATE TABLE zalando_import.stg_al_prod_availability_main
(
   column1  VARCHAR2(4000),
   column2  VARCHAR2(4000),
   column3  VARCHAR2(4000),
   column4  VARCHAR2(4000),
   column5  VARCHAR2(4000),
   column6  VARCHAR2(4000),
   column7  VARCHAR2(4000),
   column8  VARCHAR2(4000),
   column9  VARCHAR2(4000),
   column10 VARCHAR2(4000),
   column11 VARCHAR2(4000),
   column12 VARCHAR2(4000),
   column13 VARCHAR2(4000),
   column14 VARCHAR2(4000),
   column15 VARCHAR2(4000),
   column16 VARCHAR2(4000),
   column17 VARCHAR2(4000),
   column18 VARCHAR2(4000),
   column19 VARCHAR2(4000),
   column20 VARCHAR2(4000),
   column21 VARCHAR2(4000),
   column22 VARCHAR2(4000),
   column23 VARCHAR2(4000),
   column24 VARCHAR2(4000)
)
ORGANIZATION EXTERNAL
(
  TYPE ORACLE_LOADER
  DEFAULT DIRECTORY SAIKI_DATA
  ACCESS PARAMETERS 
  (
    RECORDS DELIMITED BY NEWLINE
    BADFILE SAIKI_BAD:'%a_%p.bad'
    LOGFILE SAIKI_LOG:'%a_%p.log'
    FIELDS TERMINATED BY ';'
    OPTIONALLY ENCLOSED BY '"'
    MISSING FIELD VALUES ARE NULL
  )
  LOCATION 
  (
      SAIKI_DATA:'AL_PROD_AVAILABILITY_0.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_1.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_2.csv',
      SAIKI_DATA:'AL_PROD_AVAILABILITY_3.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_4.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_5.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_6.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_7.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_8.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_9.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_10.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_11.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_12.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_13.csv', 
      SAIKI_DATA:'AL_PROD_AVAILABILITY_14.csv'
   )
)
REJECT LIMIT 0;
--
CREATE OR REPLACE TRIGGER temp_trigger BEFORE TRUNCATE ON SCHEMA 
BEGIN 
   --
   IF (UPPER(ora_dict_obj_owner) = 'CORE_PRIVATE') AND 
       UPPER(ora_dict_obj_name) IN ('TMP_PSM_AVAILABILITY_STATUS',
                                    'TMP_AL_PROD_AVAL_INT_FAIL',
                                    'TMP_AL_PROD_AVAL_STOCKS')) THEN
      --
      raise_application_error( -20001, 'No Truncate allowed...' ); 
      --
   END IF;
   --
END;
--
SET TIMING ON;
ALTER SESSION SET PLSQL_CODE_TYPE=NATIVE;
CREATE OR REPLACE FUNCTION fn_get_article_status_lists (in_list IN VARCHAR2) RETURN VARCHAR2 AS
   --
   l_final_list VARCHAR2(500);
   --
BEGIN
   --
   FOR i IN (SELECT items,
                    CASE
                       WHEN items = '12' THEN 1
                       WHEN items = '20' THEN 2
                       WHEN items = '13' THEN 3
                       ELSE 0
                    END AS status_rank
               FROM (SELECT DISTINCT TRIM(regexp_substr(in_list,
                                                        '[^,]+',
                                                        1,
                                                        LEVEL)) AS items
                       FROM dual
                     CONNECT BY INSTR(in_list, ',', 1, LEVEL - 1) > 0)
              ORDER BY status_rank)
   LOOP
      --
      l_final_list := l_final_list||','||i.items;
      IF (i.status_rank != 0) THEN EXIT;
      END IF;
      --
   END LOOP;
   --
   RETURN l_final_list||',';
   --
END;
/
ALTER SESSION SET PLSQL_CODE_TYPE=NATIVE;
ALTER FUNCTION fn_get_article_status_lists COMPILE;
SELECT fn_get_article_status_lists ('1,2,3,4,5,4,12,20,3,3,6,6,1,9') AS info FROM dual;
--
ALTER SESSION SET PLSQL_CODE_TYPE=INTERPRETED;
ALTER FUNCTION fn_get_article_status_lists COMPILE;
SELECT fn_get_article_status_lists ('1,2,3,4,5,4,12,20,3,3,6,6,1,9') AS info FROM dual;
--
SELECT numtodsinterval(150, 'DAY'),
       numtodsinterval(10, 'HOUR'),
       numtodsinterval(150, 'DAY') + numtodsinterval(10, 'HOUR')
  FROM dual;
--
SELECT SYSTIMESTAMP + 3 * INTERVAL '1' HOUR,
       SYSDATE + 3 * INTERVAL '1' MINUTE
  FROM dual;
--
SELECT extract(hour FROM systimestamp), systimestamp,
       extract(DAY FROM SYSDATE)
  FROM dual;
--
CREATE FUNCTION AnyDocuments(VARCHAR2) RETURN ANYDATASET 
PIPELINED USING DocumentMethods; -- ??
-- Virtual Column
--
ALTER TABLE f_psm_availability_status ADD is_online_for_1 NUMBER 
GENERATED ALWAYS AS (CASE WHEN LOWER(availability_status) IN ('available', 'available_without_stock') THEN 1 ELSE NULL END);
--
ALTER INDEX dep_upper_name_i INVISIBLE;
--
SELECT DISTINCT TRIM (TRANSLATE (appdomain_ids, '{}', '  ')) FROM zalando_etl.ods_zeos_partner;
--
SELECT q'[''TEST STRING'']' FROM dual;
--
