There are included security decorators for checking if a user is logged in, or what permissions the user has. These functions look in Flask session, `from flask import session`


```python
from flask_bigapp.security import login_check, permission_check

from .. import bp


@bp.route("/admin", methods=["GET"])
@login_check("logged_in", "example.login_page")
def admin_page():

    """
    login_check will NOT redirect if session['logged_in'] is equal to True
    """

    return """If the session key 'logged_in' is True, you will see this message. 
           If not, you will be redirected to the login page."""


@bp.route("/login", methods=["GET"])
@login_check("logged_in", "example.admin_page", redirect_on_value=True)
def login_page():

    """
    Due to redirect_on_value being set to false, 
    login_check will redirect if session['logged_in'] is equal to True
    """

    return """If the session key 'logged_in' is true, 
              meaning the user is logged in, you will be 
              redirected to the admin page."""


# further use
@bp.route("/login", methods=["GET"])
@login_check("logged_in", "example.login", 
             endpoint_kwargs={'url_var':'this-will-be-passed-to-the-endpoint'},
             message="You need to be logged in!",
             message_category="warning")
def system_page():

    """
    endpoint_kwargs -> .../login?url_var=this-will-be-passed-to-the-endpoint
    """

    return """If the session key 'logged_in' is true, 
              meaning the user is logged in, you will 
              be redirected to the admin page."""


@bp.route("/system", methods=["GET"])
@login_check("logged_in", "example.login", redirect_on_value=True)
@permission_check('permissions', 'www.admin', 
                  endpoint_kwargs={'coming_from':'system-page'},
                  redirect_if_no_match=['admin'],
                  message="You don't have the correct permissions to view this page."
                  message_category="danger")
def system_page():

    """
    permission_check will NOT redirect if 
    session['permissions'] contains 'admin'
    
    session['permissions'] must be set as a list, 
    session['permissions'] = ['admin', 'manager'] for example.

    endpoint_kwargs -> .../admin?coming_from=system-page
    """

    return """If the session key 'logged_in' is true, 
              meaning the user is logged in, you will 
              be redirected to the admin page."""


```