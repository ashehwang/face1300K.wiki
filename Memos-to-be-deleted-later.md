```
classes for CSS:
.login-form-container
.login-form
.errors-box

.signup-form-container
.signup-prop-1 "create a new account"
.signup-prop-2 "it's quick and easy"

Colors to try out: 

#3E4E50 dark slate gray
#F8BD7F Mellow Apricot
#FACFAD peach crayola
#9AC2C5 Opal (light blueish hue)
#7F9C96 morning blue
#4D7C8A teal blue
#A1C181 olivine
#4C86A8 steel blue
#B8F2E6 aero blue
#7EA16B asparagus
#759EB8 other blue
#95A78D grey-green

B3CDD1 C7F0BD 55868C 

#B2EDC5 magic mint
#74A57F forest green
#BAFFDF

:datetime (8 bytes)

Stores Date and Time formatted YYYY-MM-DD HH:MM:SS
Useful for columns like birth_date
:timestamp (4 bytes)

Stores number of seconds since 1970-01-01
Useful for columns like updated_at, created_at
:date (3 bytes)
Stores Date
:time (3 bytes)
Stores Time


application controller
skip_before_action :verify_authenticity_token
require_login             render json: { base: ['Invalid Credentials'] }, status: 401

sessions controller
            render json: ["Invalid email/password. Please try again."], status: 401
   make alert at some point

```