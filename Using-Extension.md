A standard example of DB-net is mentioned in [Taxi_Booking.cpn](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/cpn_models/Demo/Simulation) (Download CPN Tools to open .cpn file).

The reduced taxi booking net for state space calculation is mentioned in [DBN_Taxi_Booking_State_Space.cpn](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/cpn_models/Demo/State%20Space). The translation of the net according to the translation guidelines (mentioned in [Ch. 6](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/blob/master/report/Report/Aman_Sinha_Master_Thesis.pdf)) is shown in [DBN_Taxi_Booking_Translation.cpn](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/cpn_models/Demo/State%20Space).

The standard DB-Nets to CPN translation is shown in [DBN_CPN_Translation](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/tree/master/cpn_models/Demo/State%20Space).

System Requirements:
1.  Connection to the **internet**.
2.  Windows 7 and above. (Tested on Windows 8 only)
3.  JDK 8.
4.  CPN Tools version 4.
5.  Database used - PostgresSQL version 4.
5.  Integrated Development Environment (IDE) (Currently tested with Eclipse Mars).


Steps to execute a DB-Net model :
1.  Run the launcher as defined in [Project Setup](Project setup).
2.  Once the extension is registered in the CPN Tools extension server, start CPN Tools.
3.  Load/Create the DB-nets model in the CPN Tools. Follow modelling guidelines in [Ch. 4](https://gitlab.inf.unibz.it/Aman.Sinha/CPN_Aman/blob/master/report/Report/Aman_Sinha_Master_Thesis.pdf).
4.  If the model is not saved, then save the model. Note that the extension only works when the model is either **loaded or saved**.
5.  In the simulation toolbox, a new entry named "DBN" can be seen. Select the DBN and click anywhere on the net. A dialog box requesting the connection parameters is popped up. Provide only the database parameter and click on connect DB button. This will populate the view place (if mentioned) in the DB-nets. **DO NOT** close the dialog pop-up right now.
6.  Using the ML tool (in the simulation toolbox), used to execute text as an ML function, click on the connect function (written using text box).
7.  Provide the TCP/IP port number which was used to establish the connection in the dialog box and click connect.
8.  Upon successful connection, the action transitions and the data acquisition functions can be executed.
9.  Using the simulation toolbox one can perform simulation/execution.