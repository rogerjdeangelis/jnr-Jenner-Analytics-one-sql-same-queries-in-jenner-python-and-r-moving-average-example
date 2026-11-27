# jnr-Jenner-Analytics-one-sql-same-queries-in-jenner-python-and-r-moving-average-example

    /*---
    c:/utl/jnr-Jenner-Analytics-one-sql-same-queries-in-jenner-python-and-r-moving-average-example.sas
    ---*/

    Jenner Analytics one sql same queries in Jenner Python and r moving average example.
    
    Too long to post; see
    https://tinyurl.com/mrmay8ps
    https://github.com/rogerjdeangelis/jnr-Jenner-Analytics-one-sql-same-queries-in-jenner-python-and-r-moving-average-example

    PROBLEM
      Compute a three-day moving average of weight loss in ounces by sex

    Jenner Analytics PROC FSQL provides a bridge between Jenner, R, and Python, and vice versa.
    SQL is a self-documenting, powerful programming language, especially with extensions.

    CONTENTS
       1 C-lib extensions
         R
         options(sqldf.dll = "d:/dll/sqlean.dll")
         Python
         con.enable_load_extension(True)
         con.load_extension( "d:/dll/sqlean.dll")
         con.enable_load_extension(False)
         see this repo
       2 Input
         workx.diet
         SQL Code used in Jenner, R and Python
         round(avg(age) over (partition by sex
               order by day
               rows between 2 preceding and current row), 2) as ma3,
         count(age) over (partition by sex
               order by day
               rows between 2 preceding and current row) as n_days
       3 Jenner
       4 R
       5 Python
       6 Output

    /**************************************************************************************************************************/
    /* 1 SQL Extensions                                                                                                       */
    /**************************************************************************************************************************/

    /**************************************************************************************************************************************/
    /*   NOTE SOME OF THESE FUNCTION ARE ONLY AVAILABLE ON THE SQLITE COMMAND LINE (IE MODE)                                              */
    /*               name          define_free    json_group_array      math_ceil           radians            stddev       time_fmt_iso  */
    /*                 ->              degrees   json_group_object       math_cos            random        stddev_pop      time_fmt_time  */
    /*                ->>           dense_rank         json_insert      math_cosh        randomblob       stddev_samp           time_get  */
    /*                abs           difference         json_object   math_degrees              rank             stdev       time_get_day  */
    /*               acos         dlevenshtein          json_patch       math_exp          readfile         strfilter      time_get_hour  */
    /*              acosh                dur_h         json_pretty     math_floor            regexp          strftime   time_get_isoweek  */
    /*                age                dur_m          json_quote        math_ln    regexp_capture        string_agg   time_get_isoyear  */
    /*               asin               dur_ms         json_remove       math_log       regexp_like            strpos    time_get_minute  */
    /*              asinh               dur_ns        json_replace     math_log10    regexp_replace            substr     time_get_month  */
    /*               atan                dur_s            json_set      math_log2     regexp_substr         substring      time_get_nano  */
    /*              atan2               dur_us           json_type       math_mod            repeat           subtype    time_get_second  */
    /*              atanh        edit_distance          json_valid        math_pi           replace               sum   time_get_weekday  */
    /*               atn2               encode               jsonb       math_pow         replicate           symlink      time_get_year  */
    /*                avg                 eval         jsonb_array   math_radians           reverse               tan   time_get_yearday  */
    /*         bit_length                  exp       jsonb_extract     math_round             right              tanh         time_micro  */
    /*             blake3        fileio_append   jsonb_group_array       math_sin          rightstr      text_bitsize         time_milli  */
    /*               bm25         fileio_mkdir  jsonb_group_object      math_sinh             round     text_casefold          time_nano  */
    /*              btrim          fileio_mode        jsonb_insert      math_sqrt        row_number       text_concat           time_now  */
    /*           casefold          fileio_read        jsonb_object       math_tan              rpad     text_contains         time_parse  */
    /*         caverphone       fileio_symlink         jsonb_patch      math_tanh          rsoundex        text_count         time_round  */
    /*               ceil         fileio_write        jsonb_remove     math_trunc        rtreecheck   text_has_prefix         time_since  */
    /*            ceiling          first_value       jsonb_replace            max        rtreedepth   text_has_suffix           time_sub  */
    /*            changes                floor           jsonb_set            md5         rtreenode        text_index      time_to_micro  */
    /*               char               format           julianday         median             rtrim         text_join      time_to_milli  */
    /*        char_length       fts3_tokenizer                 lag            min       script_code   text_last_index       time_to_nano  */
    /*   character_length                 fts5   last_insert_rowid          mkdir              sha1         text_left       time_to_unix  */
    /*          charindex      fts5_get_locale          last_value            mod            sha256       text_length         time_trunc  */
    /*           coalesce          fts5_locale                lead          .mode            sha384         text_like          time_unix  */
    /*             concat       fts5_source_id                left          nlike            sha512        text_lower         time_until  */
    /*          concat_ws          fuzzy_caver             leftstr         nlower              sign         text_lpad           timediff  */
    /*                cos         fuzzy_damlev              length            now               sin        text_ltrim       to_timestamp  */
    /*               cosh       fuzzy_editdist         levenshtein      nth_value              sinh       text_repeat              total  */
    /*                cot        fuzzy_hamming                like          ntile           snippet      text_replace      total_changes  */
    /*               coth        fuzzy_jarowin          likelihood         nullif           soundex      text_reverse          translate  */
    /*              count          fuzzy_leven              likely         nupper        split_part        text_right           translit  */
    /*      crypto_blake3        fuzzy_osadist                  ln   octet_length    sqlean_version         text_rpad               trim  */
    /*      crypto_decode       fuzzy_phonetic      load_extension        offsets        sqlite_log        text_rtrim              trunc  */
    /*      crypto_encode       fuzzy_rsoundex                 log       optimize  sqlite_source_id         text_size             typeof  */
    /*         crypto_md5         fuzzy_script               log10   osa_distance    sqlite_version        text_slice           unaccent  */
    /*        crypto_sha1        fuzzy_soundex                log2           padc              sqrt        text_split           undefine  */
    /*      crypto_sha256       fuzzy_translit               lower           padl            square    text_substring              unhex  */
    /*      crypto_sha384      gen_random_uuid      lower_quartile           padr       starts_with        text_title            unicode  */
    /*      crypto_sha512                 glob                lpad   percent_rank      stats_median    text_translate    unicode_version  */
    /*          cume_dist         group_concat              lsmode     percentile         stats_p25         text_trim          unixepoch  */
    /*       current_date              hamming               ltrim  percentile_25         stats_p75        text_upper           unlikely  */
    /*       current_time                  hex           make_date  percentile_75         stats_p90              time              upper  */
    /*  current_timestamp            highlight      make_timestamp  percentile_90         stats_p95          time_add     upper_quartile  */
    /*               date               ifnull               match  percentile_95         stats_p99     time_add_date              uuid4  */
    /*           date_add                  iif           matchinfo  percentile_99        stats_perc        time_after              uuid7  */
    /*          date_part                instr           math_acos  phonetic_hash      stats_stddev       time_before         uuid_blob   */
    /*         date_trunc         jaro_winkler          math_acosh             pi  stats_stddev_pop      time_compare          uuid_str   */
    /*           datetime                 json           math_asin            pow stats_stddev_samp         time_date           var_pop   */
    /*             decode           json_array          math_asinh          power         stats_var        time_equal          var_samp   */
    /*             define    json_array_length           math_atan         printf     stats_var_pop     time_fmt_date          variance   */
    /*       define_cache  json_error_position          math_atan2         proper    stats_var_samp time_fmt_datetime         writefile   */
    /*       json_extract           math_atanh          quote                                                                  zeroblob   */
    /**************************************************************************************************************************************/

    /**************************************************************************************************************************/
    /* 2 INPUT                                                                                                                */
    /**************************************************************************************************************************/

    data workx.diet;
      input day sex$ weight @@;
    cards4;
    1 F 14 2 F 11 3 F 14 4 F 12
    5 F 15 6 F 14 7 F 13 8 F 12
    1 M 13 2 M 12 3 M 15 4 M 14
    5 M 11 6 M 16 7 M 12 8 M 15
    ;;;;
    run;

    Libname workx "d:/wpswrkx";  /*--- put this in your autoexec ---*/
    round(avg(age) over (partition by sex
       order by day
       rows between 2 preceding and current row), 2) as ma3,
    count(age) over (partition by sex
       order by day
       rows between 2 preceding and current row) as n_days

    proc print data=workx.diet;
    run;

    WORKX.DIET
    Obs    DAY    SEX    AGE

      1     1      F      14
      2     2      F      11
      3     3      F      14
     ...
     14     6      M      16
     15     7      M      12
     16     8      M      15

    /**************************************************************************************************************************/
    /* 3  JENNER                                                                                                              */
    /**************************************************************************************************************************/

    proc fsql;
    select day, sex, age,
      round(avg(age) over (partition by sex
            order by day
            rows between 2 preceding and current row), 2) as ma3,
      count(age) over (partition by sex
            order by day
            rows between 2 preceding and current row) as n_days
    from workx.diet
    order by sex, day
    ;quit;

    /**************************************************************************************************************************/
    /* 4  R                                                                                                                   */
    /**************************************************************************************************************************/

    options set=R_PATH "C:\Progra~1\R\R-4.5.2\bin\r.exe";
    proc r;
    export data=workx.diet r=diet;
    submit;
    library(sqldf)
    sqldf('
    select day, sex, age,
      round(avg(age) over (partition by sex
            order by day
            rows between 2 preceding and current row), 2) as ma3,
      count(age) over (partition by sex
            order by day
            rows between 2 preceding and current row) as n_days
    from diet
    order by sex, day
    ')
    endsubmit;
    run;

    /**************************************************************************************************************************/
    /* 5  PYTHON                                                                                                              */
    /**************************************************************************************************************************/

    options set=PROC_PYPATH "D:\py314\python.exe";
    proc python;
    export data=workx.diet python=diet;
    submit;
    import sqlite3
    import pandas as pd
    conn = sqlite3.connect(":memory:")
    diet.to_sql("diet", conn, index=False)
    query= """
    select day, sex, age,
      round(avg(age) over (partition by sex
            order by day
            rows between 2 preceding and current row), 2) as ma3,
      count(age) over (partition by sex
            order by day
            rows between 2 preceding and current row) as n_days
    from diet
    order by sex, day"""
    want = pd.read_sql_query(query, conn)
    conn.close()
    print(want)
    endsubmit;
    import python=want data=workx.want;
    run;

    /**************************************************************************************************************************/
    /* 6  OUTPUT                                                                                                              */
    /**************************************************************************************************************************/

    LIST: 27NOV2026:08:41:42
    day  sex  age    ma3  n_days
    ---  ---  ---  -----  ------
      1    F   14   14.0       1
      2    F   11   12.5       2
      3    F   14   13.0       3 (14+11+14)/3 = 39/3 =13
      4    F   12  12.33       3 (11+14+12)/3 = 37/3 =12.33
      5    F   15  13.67       3
    ...
      6    M   16  13.67       3
      7    M   12   13.0       3
      8    M   15  14.33       3

    /*--- END ---*/
    
