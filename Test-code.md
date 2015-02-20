### Stats about TLOG

The following script dumps severals basics stats about a TLOG pseudo decoded file :

    #!/bin/ksh
    
    cat ${*} | grep -vE "^\"20:" | tr ',' '\n' | awk -F ":" '{
      gsub(/"/, "", $1)
      STRINGTYPE[$1]=STRINGTYPE[$1] + 1
   
      if ( $1 == "99" ) {
          STRINGTYPE99[$2]=STRINGTYPE99[$2]+1
    
          SUBTYPE99[$2":"$3]=SUBTYPE99[$2":"$3]+1
      }
    }
    END {
    printf "\nString types \n"
    printf "----------------------------\n"

    n=asorti(STRINGTYPE, STRINGTYPE_S)
    for (i=1; i<=n; i++)
        printf "string type %s : %d\n", STRINGTYPE_S[i], STRINGTYPE[STRINGTYPE_S[i]]

    printf "\nString type 99 : indicat string \n"
    printf "----------------------------\n"

    n=asorti(STRINGTYPE99, STRINGTYPE99_S)
    for (i=1; i<=n; i++)
        printf "\tindicat string %s : %d\n", STRINGTYPE99_S[i], STRINGTYPE99[STRINGTYPE99_S[i]]
    }
    '
The output is :

    String types
    ----------------------------
    string type 00 : 52789
    string type 01 : 659576
    string type 02 : 68965
    string type 05 : 59528
    string type 06 : 1321
    string type 07 : 50417
    string type 08 : 1082
    string type 09 : 14057
    string type 10 : 341
    string type 13 : 6799
    string type 21 : 5
    string type 24 : 1720
    string type 99 : 182651
 
    String type 99 : indicat string
    ----------------------------
        indicat string 0135 : 2416
        indicat string 0136 : 1869
        indicat string 0215 : 3
        indicat string 0216 : 9052
        indicat string 0225 : 32587
        indicat string 0235 : 37108
        indicat string 0357 : 1918
        indicat string 0358 : 28897
        indicat string 0359 : 288
        indicat string 0400 : 1804
        indicat string 0512 : 51422
        indicat string 0551 : 574
        indicat string 0816 : 14713
