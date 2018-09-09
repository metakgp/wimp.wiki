1. I can't find my prof in the dropdown list.

 >This can happen because of two reasons. Either the prof's name is missing from ERP or his class venues are not given in the ERP. WIMP is not magic. It can only give the results based on existing data from the ERP. :)

2. The timetable of one of my profs is incomplete. :(
> This may happen because the data may get lost due to invalid entries in ERP. In case you are interested and know very well the venue of the prof that is missing in WIMP, you could fill [this](https://goo.gl/forms/Ce3InFgVBYjSrf2t2) google form and help us keeping track of that prof. Keep spreading knowledge with <3

3. I want to contribute to WIMP. But, when I try to populate the data by running main.py it's asking me an environment variable JSESSIONID. How can I get this thing?
> Well, it's pretty easy to get a JSESSIONID. Login to ERP. Go to Academic -> Time Table -> Subject List With TimeTable Slots. If you are using Mozilla Firefox, go to Tools -> Web Developer -> Network or press Ctrl + Shift + E. Every browser has some way to do this. Try to find that your own. Okay! Now, you've Network tab opened right in front of you. Now, select some department and in the Network tab choose the corresponding POST request and its cookie can be found in the right side. Copy the JSESSIONID and paste it in your ~/.bashrc or ~/.zshrc or whatever it is. Now, open your command line and execute the main.py file. It should run :D 

4. Some cells in the timetable contain more than one venue. Why is this?
> ERP doesn't give the timetable of the prof directly. Instead, it shows the details of every subject offered department wise under Subject List With TimeTable Slots. This happens because there are subjects which are taught by more than one prof.