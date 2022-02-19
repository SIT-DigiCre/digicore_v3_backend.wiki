## User
- id[UUID] (pk)
- username[string]
- student_number[string]
- school_grade[number]
- icon_url[string]
- discord_userid[string]
- active_limit[date]
- first_name[string]
- last_name[string]
- first_name_kana[string]
- last_name_kana[string]
- phone_number[string]
- address[string]
- parent_name[string]
- parent_cellphone_number[string]
- parent_homephone_number[string] (nullable)
- parent_address[string]
- self_introduction[string]
- short_self_introduction[string]

## Group
- id[UUID] (pk)
- name[string]
- description[string]

## GroupUser
- id[UUID] (pk)
- user_id[UUID]
- group_id[UUID]

## MembershipFee
- id[UUID]
- kind[int] (0=入部,1=継続)
- user_id[UUID]
- year[int]
- transfer_name[string]
- checked[bool]

## UserToken(Redis上で実装)
- token[string] (pk)
- user_id[UUID]



