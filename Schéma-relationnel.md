Afin de rester uniforme, l’entièreté de l’application développée est en anglais. Ceci inclut également les relations, attributs et tout autre élément de la base de données. Le [tableau des traductions des termes utilisés](Annexe#traduction-des-termes-utilisés) permet de faire le pont entre la théorie et l’implémentation réelle.

**Post-release note : primary keys are supposed to be underlined, but markdown is markdown. I think it's pretty clear which key is primary and which is foreign, but feel free to ask for help!**

```mysql
users(
  username varchar(50),
  email varchar(100),
  creation_date timestamp,
  last_login_date timestamp,
  first_name varchar(50),
  last_name varchar(50),
  phone_number varchar(20)
)

passwords(
  username varchar(50),
  password varchar(1000)
)

sports(
  id integer,
  name varchar(50)
)

practice_centers(
  id integer,
  name varchar(100),
  email varchar(100),
  web_site varchar(200),
  phone_number varchar(20)
)

recommandations(
  id integer,
  username varchar(50),
  comment varchar(1000),
  note integer,
  date timestamp
)

sport_recommendations(
  sport_id integer,
  recommendation_id integer
)

practice_center_recommendations(
  practice_center_id integer,
  recommendation_id integer
)

climates(
  name varchar(50)
)

sport_climates(
  sport_id integer,
  climate_name varchar(50)
)

practice_center_climates(
  practice_center_id integer,
  climate_name varchar(50)
)

manufacturers(
  id integer,
  name varchar(100)
)

equipment_types(
  id integer,
  name varchar(100)
)

equipments(
  id integer,
  manufacturer_id integer,
  type_id integer,
  name varchar(100),
  description varchar(1000)
)

sport_equipment_types(
  sport_id integer,
  equipment_type_id integer
)

shops(
  id integer,
  name varchar(100),
  email varchar(100),
  web_site varchar(200),
  phone_number varchar(20)
)

announces(
  id integer,
  shop_id integer,
  equipment_id integer,
  state varchar(100),
  price decimal(10, 0),
  date timestamp
)

stat_event_types(
  name varchar(20)
)

stat_events(
  id integer,
  type_name varchar(20),
  date timestamp
)
```