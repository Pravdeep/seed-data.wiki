Welcome to the seed-data wiki!
application_1532934978357_3372    app_name                  job_type      user      any_name                  RUNNING               UNDEFINED                 10%           hostname
application_1532934978357_3377  app_name                  job_type      user      any_name                  RUNNING               UNDEFINED                  10%          hostname
application_1532934978357_3376   app_name                   job_type      user      any_name                  RUNNING               UNDEFINED                  10%           hostname
application_1532934978357_3375      app_name                   job_type      user      any_name                  RUNNING               UNDEFINED                  10%          hostname
application_1532934978357_3374      app_name                   job_type      user      any_name                  RUNNING               UNDEFINED                  10%           hostname
application_1532934978357_249069        some_information_etc                job_type      any_name                   RUNNING               UNDEFINED                  95% hostname
application_1532934978357_239728        app_name                job_type    any_name        any_name                   RUNNING               UNDEFINED                  10%          hostname
application_1532934978357_89483 some_info                  job_type    user     any_name             RUNNING               UNDEFINED                  10% hostname
application_1532934978357_248180        with prog_vrsn as
(se...select cast(Stage-27)               job_type          user     any_name               RUNNING               UNDEFINED                36.1% hostname


 cat in | grep "RUNNING" | grep "any_name" | awk '{print $1}'