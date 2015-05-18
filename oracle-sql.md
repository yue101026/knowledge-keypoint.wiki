##记录常用的sql技巧和知识


########################################

第一篇：关于时间和日期


##插入前几天的数据

SELECT TO_CHAR(TO_DATE(v_yyyymmdd,'YYYYMMDD')3,'YYYYMMDD') INTO v_data_period1 FROM DUAL;


##自动删除几天前的数据

select count(1) into n from all_tables t where t.owner='DMBI' and            t.table_name='DW_MUSIC_SONGLIST_'||v_data_period1;                

        if n>0 then 

            EXECUTE IMMEDIATE 'drop table dw_music_songlist_'||v_data_period1;

        end if;

36.ADD_MONTHS

增加或减去月份

SQL> select to_char(add_months(to_date('199912','yyyymm'),2),'yyyymm') from dual;

37.LAST_DAY

返回当月日期的最后一天

SQL> select to_char(sysdate,'yyyy.mm.dd'),to_char((sysdate)+1,'yyyy.mm.dd') from dual;

select to_char(sysdate,'yyyy.mm.dd'),last_day((sysdate)+1) from dual;

38.MONTHS_BETWEEN(date2,date1)

给出date2date1的月份

select months_between(to_date('20150630','yyyymmdd'),to_date('20150401','yyyymmdd')) mon_between from dual;

39.NEW_TIME(date,'this','that')

给出在this时区=other时区的日期和时间

select to_char(sysdate,'yyyy.mm.dd hh24:mi:ss') bj_time,to_char(new_time(sysdate,'PDT','GMT'),'yyyy.mm.dd hh24:mi:ss') los_angles from dual;

40.NEXT_DAY(date,'day')

给出日期date和星期x之后计算下一个星期的日期

select next_day(SYSDATE,'MONDAY') next_day from dual;

41.SYSDATE

用来得到系统的当前日期

SQL> select to_char(sysdate,'ddmmyyyy day') from dual;

trunc(date,fmt)按照给出的要求将日期截断,如果fmt='mi'表示保留分,截断秒

SQL> select to_char(trunc(sysdate,'hh'),'yyyy.mm.dd hh24:mi:ss') hh,to_char(trunc(sysdate,'mi'),'yyyy.mm.dd hh24:mi:ss') hhmm from dual;

42.CHARTOROWID

将字符数据类型转换为ROWID类型

SQL> select rowid,rowidtochar(rowid),ename from scott.emp;

47.TO_CHAR(date,'format')

SQL> select to_char(sysdate,'yyyy/mm/dd hh24:mi:ss') from dual;

48.TO_DATE(string,'format')

将字符串转化为ORACLE中的一个日期

49.TO_MULTI_BYTE

将字符串中的单字节字符转化为多字节字符

SQL>  select to_multi_byte('高') from dual;

########################################

第二篇：如何写一个函数

   获取‘某字符串’中两个‘子字符串’之间的‘字符串‘

   1.如果v_sourceStr中不存在v_startStr，返回空值

   2.如果v_startStr后不存在v_endStr，返回v_startStr后的所有字符串

   

   FUNCTION SubString(v_sourceStr IN varchar2,v_startStr IN varchar2,v_endStr IN varchar2) return varchar2

   IS

   v_length_s number(5);

   v_str_temp varchar2(4000);

   v_num_temp number(10);

   v_result   varchar2(2000);

   BEGIN

       if v_sourceStr is null then

           return '';

       end if;

              

       v_length_s:=length(v_startStr);

       

       如果未发现v_startStr，返回空

       if instr(v_sourceStr,v_startStr)=0 then

           return '';

       end if;

       

       截取v_startStr后的字符串

       v_str_temp:=substr(v_sourceStr, instr(v_sourceStr,v_startStr)+v_length_s);

       if v_str_temp is null then

           return '';

       end if;

       

       把字符串找出以点号分割开的第n个部分

       SELECT substr('aaaa.bb.cc',1,INSTR('aaaa.bb.cc','.',1,1)1) FROM dual;

       

       根据结束字符计算要截取的长度

       if instr(v_str_temp,v_endStr)=0 then 

           v_num_temp:=500;

       else 

           v_num_temp:=instr(v_str_temp,v_endStr)1;

       end if;

       

       select trim(substr(v_str_temp, 1, v_num_temp)) into v_result from dual;

       return v_result;

       

   EXCEPTION WHEN OTHERS THEN

       return '';

   END;



########################################

第三篇：常用的字符串处理函数

http://www.cnblogs.com/WangPB/archive/2010/08/20/1804636.html

1.ASCII

返回与指定的字符对应的十进制数;

select ascii('A') A,ascii('a') a,ascii('0') zero,ascii(' ') space from dual;

2.CHR

给出整数,返回对应的字符;

select chr(54740) zhao,chr(65) chr65 from dual;

3.CONCAT

连接两个字符串;

elect concat('010','88888888')||'转23'  高乾竞电话 from dual;

4.INITCAP

返回字符串并将字符串的第一个字母变为大写;

select initcap('smith') upp from dual;


select length(regexp_replace(regexp_replace('2.3.4.56.7','([19])',''),':','')) from dual;

5.INSTR(C1,C2,I,J)

在一个字符串中搜索指定的字符,返回发现指定的字符的位置;

C1    被搜索的字符串

C2    希望搜索的字符串

I     搜索的开始位置,默认为1

J     出现的位置,默认为1

select instr('oracle traning','ra',1,2) instring from dual;

6.LENGTH

返回字符串的长度;

select name,length(name),addr,length(addr),sal,length(to_char(sal)) from .nchar_tst;

7.LOWER

返回字符串,并将所有的字符小写

select lower('AaBbCcDd')AaBbCcDd from dual;

8.UPPER

返回字符串,并将所有的字符大写

select upper('AaBbCcDd') upper from dual;

9.RPAD和LPAD(粘贴字符)

RPAD  在列的右边粘贴字符

LPAD  在列的左边粘贴字符

select lpad(rpad('gao',10,'*'),17,'*')from dual;

用法有些奇怪，要特别注意

理解为从左往右，如果不够的话用*来满足

10.LTRIM和RTRIM

LTRIM  删除左边出现的字符串

RTRIM  删除右边出现的字符串

select ltrim(rtrim('   gao qian jing   ',' '),' ') from dual;

11.SUBSTR(string,start,count)

取子字符串,从start开始,取count个

SQL> select substr('13088888888',3,8) from dual;

12.REPLACE('string','s1','s2')

string   希望被替换的字符或变量 

s1       被替换的字符串

s2       要替换的字符串

SQL> select replace('he love you','he','i') from dual;

13.SOUNDEX

返回一个与给定的字符串读音相同的字符串

SQL> create table table1(xm varchar(8));

SQL> insert into table1 values('weather');

SQL> insert into table1 values('wether');

SQL> insert into table1 values('gao');

SQL> select xm from table1 where soundex(xm)=soundex('weather');

14.TRIM('s' from 'string')

LEADING   剪掉前面的字符

TRAILING  剪掉后面的字符

如果不指定,默认为空格符

select TRIM('s' from 'string') from dual;

select TRIM(LEADING 's' from 'strsings') from dual; 去掉头部

select TRIM(TRAILING 's' from 'strsings') from dual; 去掉尾部

select TRIM('s' from 'strsings') from dual; 头尾都去掉

15.ABS

返回指定值的绝对值

SQL> select abs(100),abs(100) from dual;

19.CEIL

返回大于或等于给出数字的最小整数

SQL> select ceil(3.1415927) from dual;

23.FLOOR

对给定的数字取整数

SQL> select floor(2345.67) from dual;

28.ROUND和TRUNC

按照指定的精度进行舍入

SQL> select round(55.5),round(55.4),trunc(55.5),trunc(55.5) from dual;

ROUND(55.5) ROUND(55.4) TRUNC(55.5) TRUNC(55.5)

56          55          55          55

29.SIGN

取数字n的符号,大于0返回1,小于0返回1,等于0返回0

SQL> select sign(123),sign(100),sign(0) from dual;

50.TO_NUMBER

将给出的字符转换为数字

SQL> select to_number('1999') year from dual;

53.DUMP(s,fmt,start,length)

DUMP函数以fmt指定的内部数字格式返回一个VARCHAR2类型的值

SQL> col global_name for a30

SQL> col dump_string for a50

SQL> set lin 200

SQL> select global_name,dump(global_name,1017,8,5) dump_string from global_name;


GLOBAL_NAME                    DUMP_STRING

 

ORACLE.WORLD                   Typ=1 Len=12 CharacterSet=ZHS16GBK: W,O,R,L,D


54.EMPTY_BLOB()和EMPTY_CLOB()

这两个函数都是用来对大数据类型字段进行初始化操作的函数

55.GREATEST

返回一组表达式中的最大值,即比较字符的编码大小.

SQL> select greatest('AA','AB','AC') from dual;

56.LEAST

返回一组表达式中的最小值 

SQL> select least('啊','安','天') from dual;

注意：translate和replace的区别

SELECT TRANSLATE(song_list,','||song_list,',') FROM ods_music_song_combine

http://www.cnblogs.com/liehuzuo/archive/2011/09/21/2184273.html

57.regexp_substr

http://www.2cto.com/database/201209/154045.html，正则表达式

使用一条语句实现将'17,20,23'拆分成'17'，'20'，'23'的集合


########################################

第四篇：如何写一个过程

CREATE OR REPLACE Procedure SP_01_TRANS_DW_HH_PAR_TABLES(v_table_name VARCHAR2, v_start_date VARCHAR2, v_end_date VARCHAR2, v_tablespace_name VARCHAR2) Authid Current_User

  AS

     v_program_name   sys_log.log_name%TYPE := 'SP_01_TRANS_DW_HH_PAR_TABLES';

     v_row_count      sys_log.row_count%TYPE := 0;

     err  exception;

     v_sql         varchar2(2000);

     v_table_name2         varchar2(2000);

     m     integer;

     n     integer;

     

     CURSOR c_table_name IS select distinct t.table_name

                            from user_tables t, User_Extents t1

                            where t.table_name=t1.Segment_Name

                              and t.table_name >= v_table_name||'_'||v_start_date

                              and t.table_name <= v_table_name||'_'||v_end_date

                              and t.table_name like v_table_name||'%'

                              and t1.tablespace_name='DW1_12'

                              and t1.segment_type='TABLE PARTITION'

                            order by t.table_name;

 BEGIN



       OPEN c_table_name;

       LOOP

          FETCH c_table_name INTO v_table_name2;

          EXIT WHEN c_table_name%NOTFOUND;


          BEGIN

              PKG_TOOLS.writeLog(v_program_name, v_table_name2, 'start', v_row_count, 0);

              v_row_count := 0;



              v_sql:='create table '||v_table_name2||'_2 tablespace '||v_tablespace_name||' compress for all operations nologging as select * from '||v_table_name2||' ';

              EXECUTE IMMEDIATE v_sql;

              v_row_count := SQL%ROWCOUNT;


              PKG_TOOLS.writeLog(v_program_name, v_table_name2, 'end', v_row_count, 1);


              v_row_count := 0;

              

              

              EXECUTE IMMEDIATE 'select count(1) from '||v_table_name2||'_2' into m;

              EXECUTE IMMEDIATE 'select count(1) from '||v_table_name2 into n;


              if m = n then

                 EXECUTE IMMEDIATE 'drop table '||v_table_name2;

                 EXECUTE IMMEDIATE 'rename '||v_table_name2||'_2 to '||v_table_name2;

              end if;

              


          EXCEPTION

             WHEN OTHERS THEN

             ROLLBACK;

             PKG_TOOLS.writeLog(v_program_name, v_table_name2, 'exception:'||SQLERRM, v_row_count, 9);

          END;

       END LOOP;

       CLOSE c_table_name;


END;


#######################################

第五篇:系统环境方面

UID

返回标识当前用户的唯一整数

SQL> show user

SQL> select username,user_id from dba_users where user_id=uid;


USER

返回当前用户的名字

SQL> select user from  dual;

SQL> select userenv('lang') from dual;



########################################

第六篇：如何创建包，过程，函数

如何创建包


 create PACKAGE pkg_auto_clean is

 end;

 create or replace package body pkg_auto_clean

 is 

 end;


如果写过程

create or replace procedure GetSumAndSub is

end GetSumAndSub；


过程内变量的赋值

  v_yyyymmdd2 := substr(v_yyyymmdd,1,4)||''||substr(v_yyyymmdd,5,2)||''||substr(v_yyyymmdd,7,2);


########################################

第七篇 ：sqlplus的登陆方式

sqlplus sys/duomi0809oracle as sysdba



赋予某个用户部分dba的权限

grant select on DBA_DATA_FILES to dmbi;

grant select on DBA_FREE_SPACE to dmbi;



如何进行关联更新

UPDATE st_dm_vip_pay_src_dd t1

SET t1.from_src=(SELECT t2.from_src_name FROM dim_vip_pay_src t2

WHERE t1.from_src=t2.from_src)

WHERE EXISTS (SELECT 1 

FROM dim_vip_pay_src t2

WHERE t1.from_src=t2.from_src)

参考这个网址：

http://it.oyksoft.com/post/641/


如何删除分区

EXECUTE IMMEDIATE 'alter table ST_DM_PLAY_SONG_DD truncate partition P'||v_yyyymmdd;

EXECUTE IMMEDIATE 'alter table ST_DM_PLAY_SONG_DD move partition P'||v_yyyymmdd||' compress';


Oracle Parallel使用

 

oracle 并行(Parallel)使用

 

如何并行查询

SELECT /*+ Parallel(t,8) */ * FROM emp t;  

SELECT /*+ Parallel(8) */ * FROM emp t;  

SELECT /*+ Parallel */ * FROM emp t; 



如何在shell里面查找文件

 find . name "*.sh" | xargs grep "ST_DM_PAY_RING_TOUNICOM_WEEK"


表的增量更新

INSERT INTO ldt_temp3

SELECT t1.name FROM ldt_temp4 t1,ldt_temp3 t2

WHERE t1.name=t2.name(+) AND t2.name IS NULL



如何在过程里使用游标

       OPEN c_day_id;

        LOOP

           FETCH c_day_id INTO v_day_id;

           EXIT WHEN c_day_id%NOTFOUND;


           if substr(v_day_id,7,2)<>'01' then

              v_sql:=''||

                     'insert into st_output_second_active_mm_tm2  '||

                     ' select /*+ Parallel(18) */ distinct t.user_id from'||

                     ' (select t.user_id from st_output_second_active_mm_tm1 t minus select t.user_id from st_output_second_active_mm_tm2 t) t, '||

                     '  dw_dm_active_r_'||v_day_id||'@dmbi3 t1 where to_char(t.user_id)=t1.user_id';

              EXECUTE IMMEDIATE v_sql;

              v_row_count := SQL%ROWCOUNT;

              commit;

           end if;


           PKG_TOOLS.writeLog(v_program_name, v_yyyymm, 'mid'||v_day_id, v_row_count, 0);



        END LOOP;

        CLOSE c_day_id;
