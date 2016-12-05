###Manual Tests

An additional assignment was given to document functional requirements. In Ruby we use RSpec which indeed work with manual tests and this program only need code to compile and run tests. So I will add links to commits that the team has made, the commits add testmodels.

**LinkedIn login test**
[The commit that shows the code.](https://github.com/kenigbolo/Chafity/commit/0e2e9824ec970dc2506b84924ccbeb5c7e653679)
Description:
*Get user info with LinkedIn. The made-up data:

:first_name => 'Nameman',

:last_name => 'Namingson',

:location => 'China',

:headline => 'qwertwert',

:industry => 'Education',

:email => 'nameman@emails.cn',

:description => 'describing things'

*Check if the database has the correct info.

**Charity creation test**
[The commit that shows the code.](https://github.com/kenigbolo/Chafity/commit/aa22b0198e96978bf1a6bf84f4445812e25b063c)
Description:
*Get user info with the register page. The made-up data:

name = "Kevin"

address = "Something street"

total_amount = "100"

iban = "EE34342"

registration_number = "123"

country = "Estonia"

created_at = "2016-10-25 16:00:00"

updated_at=  "2016-10-26 16:00:00"

*Check if the database has the correct info

**Message creation test**
[The commit that shows the code.](https://github.com/kenigbolo/Chafity/commit/3aa369194891b7bd86772f2b227eda384ddfc283)
Description:
*Get message info from a sent message. The made-up data:
message.created_at = "2016-10-22 14:34:00"updated_at = "2016-10-22 14:34:00"

sender_id = "1"

receiver_id = "2"

message_body = "I want to talk to you!!!"

appointment_date = "2016-10-23 16:00:00"

*Check if the database has the correct info

### Cucumber

We also used Ruby-s own Cucumber as a neat way of doing acceptance testing. It works with scenarios, which makes it easier for business and IT do understand hence making it also easy to test specifications. The features and code are on our [features](https://github.com/kenigbolo/Chafity/tree/master/features) folder. Just go there and with the `cucumber` command it is possible to run different tests. For more info please refer to the Cucumber [wiki](https://github.com/cucumber/cucumber/wiki/Running-Features)