# Table of Contents

1.  [Errant Outfitters - Login / Logout](#org38e2355)
    1.  [Guest / User Determination](#org9b042dc)
        1.  [Server session | Data](#orgbd3de9d)
        2.  [Server side | What do we need to do?](#org359c2b1)
        3.  [Client side | What do we need to do?](#orga6a16c6)
    2.  [OAuth - Determined in very distant future](#org4e1393d)


<a id="org38e2355"></a>

# Errant Outfitters - Login / Logout


<a id="org9b042dc"></a>

## Guest / User Determination

By default - A user landing on our page is a guest\
Determination of Guest or User status is based on the clients browser cookie and the server session\
The cookie uses the session sid to manage this


<a id="orgbd3de9d"></a>

### Server session | Data

UserId - Is this all we need?\
Question : Should we just attach isLoggedIn - on the session?\
Or do we use the User table as storage for that?


<a id="org359c2b1"></a>

### Server side | What do we need to do?

1.  Basic Login/Logout

    This is our basic notion of how to facilitate login/logout on the server
    
        router.post('/login', async (req, res, next) => {
            try {
        	const user = await User.findOne({where: {email: req.body.email}});
        	if(user && User.verifyPassword(user, req.body.password)) {
        	    req.session.loggedIn = user.id;
        	    if(user.role === 'admin') {
        		res.status(202).send({role: user.role});
        	    }
        	    else {
        		res.status(202).send({role: 'student', studentId: user.studentId});
        	    }
        	}
        	else {
        	    // User password bad
        	    res.status(404).send();
        	}
            }
            catch(e) {
        	// User not found by email
        	console.log(e);
        	res.status(404).send();
            }
        });
        
        router.get('/logout', (req, res, next) => {
            req.session.destroy();
            res.status(202).send();
        });
        
        router.get('/checkLoggedIn', async (req, res, next) => {
            if(req.session.loggedIn) {
        	try {
        	    const user = await User.findByPk(req.session.loggedIn);
        	    res.status(202).send({role: user.role, studentId: user.studentId});
        	}
        	catch(e) {
        	    res.status(404).send();
        	}
            }
            else res.send();
        });

2.  Basic Hashing and password checking util

    This will be used on User Create and we will need a User checkPassword() model method\
    that uses this function.
    
        const crypto = require('crypto');
        
        function hashPassword(password) {
            const secret = "I'm a teapot" || process.env.HASH_SALT;
            return crypto.createHmac('sha256', secret)
        	  .update(password)
        	  .digest('hex');
        }
        
        module.exports = {hashPassword};


<a id="orga6a16c6"></a>

### Client side | What do we need to do?

1.  Create new user form

     Form will allow new user to be added to DB\
        Everything we need to complete User model\
        What is required?\
          * Email - Required\
          * Password - Required\
          * First Name - Allow null - User will be asked this info upon purchase for shipping\
          * Last Name - Allow null - User will be asked this info upon purchase for shipping\
    	 Required if user makes purchase - Address?\
    We suspect will be well lived as independent of the rest of the SPA Landing application
    
    After create action is performed - We update the server session and appropriate redux slice (userStore)\
      On server create User success - Redirect to back Landing Page\
      redux userStore - userStatus = Defaults to 'guest', changes to user ID based on login

2.  Login/Logout Form\

    This will live in the UserHeader.js component. Is the only place where this actually happens\
    If user logs in the component will only render with a logout button


<a id="org4e1393d"></a>

## OAuth - Determined in very distant future