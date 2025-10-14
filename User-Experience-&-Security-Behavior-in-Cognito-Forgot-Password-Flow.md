# Initial Background

 The authentication and authorization of users into the Saayam webapp is maintained and managed by AWS Cognito. It does so by storing user credentials in app clients in respective user pools. The Saayam web app also has the forgot password functionality managed by Cognito in scenarios, the password is forgotten and has to be reset. 

# Testing performed on the password reset functionality
 
 The forgot password option was tested thoroughly, and based on that, a few observations were made:
 
1. The user submits an email different from the one used in the login page before requesting a password reset.
2. The user submits an email that is not present in the user pool of any app client.
3. The user submits an old reset code to authorize a password change.
4. The user submits the email registered in the web app and present in the user pool.

# Observations

## **Scenarios 1 & 2:** 

When the user enters an incorrect or non-existent email:

1. The user is still redirected to the password reset page.
1. But no reset code is sent to the provided email address.

Though an error is an option seen in situations like these, it is the default Cognito behaviour as a built-in protection against ERROR-BASED USER ENUMERATION attacks, where attackers discover if an account exists by analyzing error messages. Even though the user is redirected to the password-reset page, a code would not be sent to the user, ultimately preventing any unauthorized password changes.

## **Scenarios 3 & 4:**

Cognito follows an expected flow in the last 2 scenarios:

* Cognito throws an error when an old or expired code is used.
* Cognito successfully sends a reset code when a registered email is provided.

## How Cognito works in the background:

When a legitimate user requests a password reset:

* Cognito sends a reset code to the user’s email.
* It also returns a 200 OK response along with the parameter **CodeDeliveryDetails**, indicating that a code was sent.

When a non-existent user makes the same request:

* Cognito still returns 200 OK (to prevent enumeration).
* But does not include CodeDeliveryDetails in the response,
* Resulting in no email being sent.

Since the web frontend handles redirection, users are redirected to the reset page even if no code was sent. By validating whether the **CodeDeliveryDetails** object exists or is not empty, the frontend can detect whether a reset code was truly issued.

# Workarounds

**It is suggested to keep the Cognito feature and not change its behaviour.**

1. Update the UX/frontend logic to include a message similar to "If an account exists with this email, you'll receive a reset code within X minutes." and redirect the user back to the login page Y minutes or a delay after the user visits the reset page.

2. Redirect the user to the reset password page only when the response includes a valid **CodeDeliveryDetails** parameter, but display a message "If an account exists with the email, you will receive instructions to reset your password in your mail" on the login page. If not, remain on the current page and show the generic message: “If an account exists with this email, you’ll receive instructions to reset your password.”



 




