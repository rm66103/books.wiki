# Account Confirmation #



## Phone confirmation: ##

**Settings**

in your `.env` you can set the following environment variables 

```
TEST_SMS=False
SMS_VERIFICATION=False
```

`TEST_SMS` controls if SMS verification happens during `python manage.py test`. 
`SMS_VERIFICATION` controls if SMS verification happens while the application server is running.

**Process**

1. The phone confirmation number is created when the account is created. 

2. The phone confirmation text is sent when the account is created.

3. The user visits the link that confirms the phone number.
 
**The model**
Here is an excerpt from our account model.

```python
class Account(AbstractUser):

    ...

    phone_confirmation_number = models.CharField(max_length=32, default=generate_confirmation_number)
    phone_confirmed_at = models.DateTimeField(blank=True, null=True)

    ...

    def save(self, *args, **kwargs):
        send_sms = (settings.TEST_SMS and kwargs.pop('send_sms', False)) or settings.SMS_VERIFICATION

        if not self.pk:
            self.set_phone_confirmation_number()
            self.set_password(self.password)

            if send_sms:
                '''
                    In this case,
                    We rely on a user to verify their phone number.
                    - Production
                ''' 
                self.send_phone_confirmation_sms()
            
            else:           
                '''
                    In this case,
                    We confirm the phone number.
                    - Testing
                    - Development
                ''' 
                self.confirm_phone_number(save=False)

        super(Account, self).save(*args, **kwargs)

    def set_phone_confirmation_number(self, save=False):
        self.phone_confirmation_number = generate_confirmation_number()

        if save: 
            self.save()

    def send_phone_confirmation_sms(self):
        AccountSMS().confirm_account_phone_sms(self)
```
The confirmation number is used during account confirmation. 
The presence of `phone_number_confirmed_at` means the account is verified.  
