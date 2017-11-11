## FastCGI

### Nginx

calling interpreter via FastCGI

```
        location /api/interpreter {

            fastcgi_connect_timeout 60;
            fastcgi_send_timeout 180;
            fastcgi_read_timeout 180;
            fastcgi_buffer_size 128k;
            fastcgi_buffers 4 256k;
            fastcgi_busy_buffers_size 256k;
            fastcgi_temp_file_write_size 256k;
            fastcgi_intercept_errors on;

            client_max_body_size 24M;
            client_body_buffer_size 128k;

            if ($request_method = 'OPTIONS') {
              add_header 'Access-Control-Allow-Origin' '*';
              add_header 'Access-Control-Allow-Credentials' 'true';
              add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
              add_header 'Access-Control-Allow-Headers' 'DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
              add_header 'Access-Control-Max-Age' 3600;
              add_header 'Content-Type' 'text/plain charset=UTF-8';
              add_header 'Content-Length' 0;
              return 204;
            }

            include        /etc/nginx/fastcgi_params;
            fastcgi_pass   unix:/var/run/interpreter.socket;
            fastcgi_param HTTP_PROXY "";
        }
```


## supervisord config

```
[fcgi-program:interpreter]
socket=unix:///var/run/interpreter.socket
socket_owner=www-data
socket_mode=0660
environment=
    OVERPASS_FCGI_MAX_REQUESTS=1000,
    OVERPASS_FCGI_MAX_ELAPSED_TIME=900
command=/srv/osm3s/cgi-bin/interpreter
numprocs=12
#command=valgrind --tool=memcheck --leak-check=full --log-file=/tmp/MyAppValgrind.log /srv/osm3s/cgi-bin/interpreter
#numprocs=1
priority=999
process_name=%(program_name)s_%(process_num)02d
user=overpass-client
autorestart=true
autostart=true
startsecs=1
startretries=3
stopsignal=QUIT
stopwaitsecs=10
redirect_stderr=true
stdout_logfile=/var/log/interpreter.log
stdout_logfile_maxbytes=10MB
```

## Other files

### rules_delta_completed.sh

```sh
#!/usr/bin/env bash

# Copyright 2008, 2009, 2010, 2011, 2012 Roland Olbricht
#
# This file is part of Overpass_API.
#
# Overpass_API is free software: you can redistribute it and/or modify
# it under the terms of the GNU Affero General Public License as
# published by the Free Software Foundation, either version 3 of the
# License, or (at your option) any later version.
#
# Overpass_API is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU Affero General Public License
# along with Overpass_API.  If not, see <http://www.gnu.org/licenses/>.

if [[ -z $1  ]]; then
{
  echo Usage: $0 database_dir
  exit 0
};
fi

DB_DIR=$1

EXEC_DIR="`dirname $0`/"
if [[ ! ${EXEC_DIR:0:1} == "/" ]]; then
{
  EXEC_DIR="`pwd`/$EXEC_DIR"
};
fi

pushd "$EXEC_DIR"


if [[ ! -a $DB_DIR/area_version ]]; then
  echo "init" >>$DB_DIR/area_version
fi


while [[ true ]]; do
{
  echo "`date '+%F %T'`: update started" >>$DB_DIR/rules_loop.log
  AREA_VERSION="$(cat $DB_DIR/osm_base_completed_version)"
  sed "s/{{area_from_version}}/$(cat $DB_DIR/area_version)/g" $DB_DIR/rules/areas_delta_completed.osm3s | sed "s/{{area_to_version}}/$AREA_VERSION/g" | ./osm3s_query --progress --rules
  echo $AREA_VERSION > $DB_DIR/area_version
  echo "`date '+%F %T'`: update finished" >>$DB_DIR/rules_loop.log
  sleep 3600
}; done
```

### apply_osc_to_db.sh

```sh

#!/usr/bin/env bash

# Copyright 2008, 2009, 2010, 2011, 2012 Roland Olbricht
#
# This file is part of Overpass_API.
#
# Overpass_API is free software: you can redistribute it and/or modify
# it under the terms of the GNU Affero General Public License as
# published by the Free Software Foundation, either version 3 of the
# License, or (at your option) any later version.
#
# Overpass_API is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU Affero General Public License
# along with Overpass_API.  If not, see <http://www.gnu.org/licenses/>.

if [[ -z $3  ]]; then
{
  echo "Usage: $0 replicate_dir start_id --meta=(attic|yes|no)"
  exit 0
}; fi

EXEC_DIR="`dirname $0`/"
if [[ ! ${EXEC_DIR:0:1} == "/" ]]; then
{
  EXEC_DIR="`pwd`/$EXEC_DIR"
}; fi

DB_DIR=`$EXEC_DIR/dispatcher --show-dir`

if [[ ! -d $DB_DIR ]] ; then
    echo "Can't find DB_DIR. Returned value: $DB_DIR"
    exit 1;
fi

REPLICATE_DIR="$1"
if [[ ! ${REPLICATE_DIR:0:1} == "/" ]]; then
{
  REPLICATE_DIR="`pwd`/$REPLICATE_DIR"
}; fi

START=$2
META=

if [[ $3 == "--meta=attic" ]]; then
  META="--keep-attic"
elif [[ $3 == "--meta=yes" || $3 == "--meta" ]]; then
  META="--meta"
elif [[ $3 == "--meta=no" ]]; then
  META=
else
{
  echo "You must specify --meta=yes or --meta=no"
  exit 0
}; fi

get_replicate_filename()
{
  printf -v TDIGIT3 %03u $(($1 % 1000))
  ARG=$(($1 / 1000))
  printf -v TDIGIT2 %03u $(($ARG % 1000))
  ARG=$(($ARG / 1000))
  printf -v TDIGIT1 %03u $ARG
  REPLICATE_TRUNK_DIR=$TDIGIT1/$TDIGIT2/
  REPLICATE_FILENAME=$TDIGIT1/$TDIGIT2/$TDIGIT3
};

get_osm_completed_version()
{
   DATA_COMPLETED=`cat $DB_DIR/osm_base_completed_version`
   
   TXN_ACTIVE_LIST_LINE=`grep "^txnActiveList" <$REPLICATE_DIR/$REPLICATE_FILENAME.state.txt`
   TXN_ACTIVE_LIST=${TXN_ACTIVE_LIST_LINE:14}
  
   if [ -z "$TXN_ACTIVE_LIST" ]; then
     TIMESTAMP_LINE=`grep "^timestamp" < $REPLICATE_DIR/$REPLICATE_FILENAME.state.txt`
     DATA_COMPLETED=${TIMESTAMP_LINE:10}
   fi
}


collect_minute_diffs()
{
  TEMP_DIR=$1
  TARGET=$(($START + 1))

  get_replicate_filename $TARGET

  while [[ ( -s $REPLICATE_DIR/$REPLICATE_FILENAME.state.txt ) && ( $(($START + 14400)) -ge $(($TARGET)) ) && ( `du -m $TEMP_DIR | awk '{ print $1; }'` -le 4096 ) ]];
  do
  {
    get_osm_completed_version
    printf -v TARGET_FILE %09u $TARGET
    gunzip <$REPLICATE_DIR/$REPLICATE_FILENAME.osc.gz >$TEMP_DIR/$TARGET_FILE.osc
    TARGET=$(($TARGET + 1))
    get_replicate_filename $TARGET
  };
  done
  TARGET=$(($TARGET - 1))
};


apply_minute_diffs()
{
  ./update_from_dir --osc-dir=$1 --version=$DATA_VERSION $META --flush-size=0 --parallel=8
  EXITCODE=$?
  while [[ $EXITCODE -ne 0 ]];
  do
  {
    sleep 60
    ./update_from_dir --osc-dir=$1 --version=$DATA_VERSION $META --flush-size=0 --parallel=8
    EXITCODE=$?
  };
  done
  DIFF_COUNT=$(($DIFF_COUNT + 1))
};


update_state()
{
  get_replicate_filename $TARGET
  TIMESTAMP_LINE=`grep "^timestamp" <$REPLICATE_DIR/$REPLICATE_FILENAME.state.txt`
  while [[ -z $TIMESTAMP_LINE ]]; do
  {
    sleep 5
    TIMESTAMP_LINE=`grep "^timestamp" <$REPLICATE_DIR/$REPLICATE_FILENAME.state.txt`
  }; done
  DATA_VERSION=${TIMESTAMP_LINE:10}
};


echo >>$DB_DIR/apply_osc_to_db.log

mkdir -p $DB_DIR/augmented_diffs/
DIFF_COUNT=0

# update_state

pushd "$EXEC_DIR"

while [[ true ]]; do
{
  if [[ $START == "auto" ]]; then
  {
    START=`cat $DB_DIR/replicate_id`
  }; fi

  echo "`date '+%F %T'`: updating from $START" >>$DB_DIR/apply_osc_to_db.log

  TEMP_DIR=`mktemp -d /tmp/osm-3s_update_XXXXXX`
  collect_minute_diffs $TEMP_DIR

  if [[ $TARGET -gt $START ]]; then
  {
    echo "`date '+%F %T'`: updating to $TARGET" >>$DB_DIR/apply_osc_to_db.log

    update_state

    apply_minute_diffs $TEMP_DIR

    echo "$TARGET" >$DB_DIR/replicate_id
    
    echo "$DATA_COMPLETED" > $DB_DIR/osm_base_completed_version

    echo "`date '+%F %T'`: update complete" $TARGET >>$DB_DIR/apply_osc_to_db.log
  };
  else
  {
    sleep 5
  }; fi

  rm -f $TEMP_DIR/*
  rmdir $TEMP_DIR

  START=$TARGET
}; done

