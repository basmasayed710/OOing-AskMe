# Project1
#include<iostream>
#include<bits/stdc++.h>
using namespace std;

/////////////////////////////// Helper Methods ///////////////////////////////
vector<string> ReadFileLines(string path) {
    vector<string> lines;

    fstream file_handler(path.c_str());

    if (file_handler.fail()) {
        cout << "\n\nERROR: Can't open the file\n\n";
        return lines;
    }
    string line;

    while (getline(file_handler, line)) {
        if (line.size() == 0)
            continue;
        lines.push_back(line);
    }

    file_handler.close();
    return lines;
}

void WriteFileLines(string path, vector<string> lines, bool append = true) {
    auto status = ios::in | ios::out | ios::app;

    if (!append)
        status = ios::in | ios::out | ios::trunc;	// overwrite

    fstream file_handler(path.c_str(), status);

    if (file_handler.fail()) {
        cout << "\n\nERROR: Can't open the file\n\n";
        return;
    }
    for (auto line : lines)
        file_handler << line << "\n";

    file_handler.close();
}

vector<string> SplitString(string s, string delimiter = ",") {
    vector<string> strs;

    int pos = 0;
    string substr;
    while ((pos = (int) s.find(delimiter)) != -1) {
        substr = s.substr(0, pos);
        strs.push_back(substr);
        s.erase(0, pos + delimiter.length());
    }
    strs.push_back(s);
    return strs;
}

int ToInt(string str) {
    istringstream iss(str);
    int num;
    iss >> num;

    return num;
}

int ReadInt(int low, int high) {
    cout << "\nEnter number in range " << low << " - " << high << ": ";
    int value;

    cin >> value;

    if (low <= value && value <= high)
        return value;

    cout << "ERROR: invalid number...Try again\n";
    return ReadInt(low, high);
}

int ShowReadMenu(vector<string> choices) {
    cout << "\nMenu:\n";
    for (int ch = 0; ch < (int) choices.size(); ++ch) {
        cout << "\t" << ch + 1 << ": " << choices[ch] << "\n";
    }
    return ReadInt(1, choices.size());
}
//////////////////////////////////////////////////////////////

class User {
private:
    int user_id;		// internal system ID
    string user_name;
    string password;
    string name;
    string email;
    int allow_anonymous_questions;	// 0 or 1

public:
    vector<int> questions_id_from_me;
    // From question id to list of questions IDS on this question (thread questions) - For this user
    map<int, vector<int>> questionid_questionidsThead_to_map;

    User() {
        user_id = allow_anonymous_questions = -1;
    }

    User(string line) {
        vector<string> substrs = SplitString(line);
        assert(substrs.size() == 6);

        user_id = ToInt(substrs[0]);
        user_name = substrs[1];
        password = substrs[2];
        name = substrs[3];
        email = substrs[4];
        allow_anonymous_questions = ToInt(substrs[5]);
    }

    int Get_User_Id() {
        return user_id;
    }

    void Set_User_Id(int id) {
        user_id = id;
    }

    string Get_Name() {
        return name;
    }

    void Set_Name(string name) {
        name = name;
    }

    string Get_User_Password() {
        return password;
    }

    void Set_User_Password(string pas) {
        password = pas;
    }

    string Get_User_Email() {
        return email;
    }

    void Set_User_Email(string mail) {
        email = mail;
    }

    string ToString() {
        ostringstream oss;
        oss << user_id << "," << user_name << "," << password << "," << name << "," << email << "," << allow_anonymous_questions;

        return oss.str();
    }

    void Print() {
        cout << "User " << user_id << ", " << user_name << " " << password << ", " << name << ", " << email << "\n";
    }
};

class Question {
private:
    int question_id;
    // To support thread. Each question look to a parent question
    // -1 No parent (first question in the thread)
    int parent_question_id;
    int from_user_id;
    int to_user_id;
    int is_anonymous_questions;	// 0 or 1
    string question_text;
    string answer_text;			// empty = not answered

public:
    Question() {
        question_id = parent_question_id = from_user_id = to_user_id = -1;
        is_anonymous_questions = 1;
    }

    Question(string line) {
        vector<string> substrs = SplitString(line);
        assert(substrs.size() == 7);

        question_id = ToInt(substrs[0]);
        parent_question_id = ToInt(substrs[1]);
        from_user_id = ToInt(substrs[2]);
        to_user_id = ToInt(substrs[3]);
        is_anonymous_questions = ToInt(substrs[4]);
        question_text = substrs[5];
        answer_text = substrs[6];
    }

    int Get_Question_Id() {
        return question_id;
    }

    void Set_Question_Id(int id) {
        question_id = id;
    }

    string Get_Answer_Text() {
        return answer_text;
    }

    void Set_Answer_Text(string text) {
        answer_text = text;
    }

    int Get_Parent_Question_Id() {
        return parent_question_id;
    }

    void Set_Parent_Question_Id(int id) {
        parent_question_id = id;
    }

    int Get_Is_Anonymous_Question() {
        return is_anonymous_questions;
    }

    void Set_Is_Anonymous_Question(int is_anonymous) {
        is_anonymous_questions = is_anonymous;
    }

    string Get_Question_Text() {
        return question_text;
    }

    void Set_Question_Text(string question) {
        question_text = question;
    }

    int Get_From_User_Id() {
        return from_user_id;
    }

    void Set_From_User_Id(int user_id) {
        from_user_id = user_id;
    }

    int Get_To_User_Id() {
        return to_user_id;
    }

    void Set_To_User_Id(int user_id) {
        to_user_id = user_id;
    }

    string ToString() {
        ostringstream oss;
        oss << question_id << "," << parent_question_id << "," << from_user_id << "," << to_user_id << "," << is_anonymous_questions << "," << question_text << "," << answer_text;

        return oss.str();
    }

    void PrintToQuestion() {
        string prefix = "";

        if (parent_question_id != -1)
            prefix = "\tThread: ";

        cout << prefix << "Question Id (" << question_id << ")";
        if (!is_anonymous_questions)
            cout << " from user id(" << from_user_id << ")";
        cout << "\t Question: " << question_text << "\n";

        if (answer_text != "")
            cout << prefix << "\tAnswer: " << answer_text << "\n";
        cout << "\n";
    }

    void PrintFromQuestion() {
        cout << "Question Id (" << question_id << ")";
        if (!is_anonymous_questions)
            cout << " !AQ";

        cout << " to user id(" << to_user_id << ")";
        cout << "\t Question: " << question_text;

        if (answer_text != "")
            cout << "\tAnswer: " << answer_text << "\n";
        else
            cout << "\tNOT Answered YET\n";
    }

    void PrintFeedQuestion() {
        if (parent_question_id != -1)
            cout << "Thread Parent Question ID (" << parent_question_id << ") ";

        cout << "Question Id (" << question_id << ")";
        if (!is_anonymous_questions)
            cout << " from user id(" << from_user_id << ")";

        cout << " To user id(" << to_user_id << ")";

        cout << "\t Question: " << question_text << "\n";
        if (answer_text != "")
            cout << "\tAnswer: " << answer_text <<"\n";
    }
};

class QuestionsManager {
private:
    // From question id to list of questions IDS on this question (thread questions) - All users
    map<int, vector<int>> questionid_questionidsThead_to_map;

    // Map the question id to question object. Let's keep one place ONLY with the object
    // When you study pointers, easier handling
    map<int, Question> questionid_questionobject_map;

    int last_id;

public:
    QuestionsManager() {
        last_id = 0;
    }

    // Used in Answering a question for YOU.
// It can be any of your questions (thread or not)
    int ReadQuestionIdAny(User &user) {
        int question_id;
        cout << "Enter Question id or -1 to cancel: ";
        cin >> question_id;

        if (question_id == -1)
            return -1;

        if (!questionid_questionobject_map.count(question_id)) {
            cout << "\nERROR: No question with such ID. Try again\n\n";
            return ReadQuestionIdAny(user);
        }
        Question &question = questionid_questionobject_map[question_id];

        if (question.Get_To_User_Id() != user.Get_User_Id()) {
            cout << "\nERROR: Invalid question ID. Try again\n\n";
            return ReadQuestionIdAny(user);
        }
        return question_id;
    }

    // Used to ask a question on a specific thread for whatever user
    int ReadQuestionIdThread(User &user) {
        int question_id;
        cout << "For thread question: Enter Question id or -1 for new question: ";
        cin >> question_id;

        if (question_id == -1)
            return -1;

        if (!questionid_questionidsThead_to_map.count(question_id)) {
            cout << "No thread question with such ID. Try again\n";
            return ReadQuestionIdThread(user);
        }
        return question_id;
    }

    void AnswerQuestion(User &user) {
        int question_id = ReadQuestionIdAny(user);

        if (question_id == -1)
            return;

        Question &question = questionid_questionobject_map[question_id];

        question.PrintToQuestion();

        if (question.Get_Answer_Text() != "")
            cout << "\nWarning: Already answered. Answer will be updated\n";

        cout << "Enter answer: ";	// if user entered comma, system fails :)
        string answer;
        getline(cin, answer);	// read last enter
        getline(cin, answer);
        question.Set_Answer_Text(answer);
    }

    void LoadDatabase() {
        last_id = 0;
        questionid_questionidsThead_to_map.clear();
        questionid_questionobject_map.clear();

        vector<string> lines = ReadFileLines("18_questions.txt");
        for (auto &line : lines) {
            Question question(line);
            last_id = max(last_id, question.Get_Question_Id());

            questionid_questionobject_map[question.Get_Question_Id()] = question;

            if (question.Get_Parent_Question_Id() == -1)
                questionid_questionidsThead_to_map[question.Get_Question_Id()].push_back(question.Get_Question_Id());
            else
                questionid_questionidsThead_to_map[question.Get_Parent_Question_Id()].push_back(question.Get_Question_Id());
        }
    }

    void UpdateDatabase() {
        vector<string> lines;

        for (auto &pair : questionid_questionobject_map)
            lines.push_back(pair.second.ToString());

        WriteFileLines("18_questions.txt", lines, false);
    }

    void AskQuestion(User &user, pair<int, int> to_user_pair) {
        Question question;

        if (!to_user_pair.second) {
            cout << "Note: Anonymous questions are not allowed for this user\n";
            question.Set_Is_Anonymous_Question(0);
        } else {
            cout << "Is anonymous questions?: (0 or 1): ";
            int ans;
            cin >> ans;
            question.Set_Is_Anonymous_Question(ans);
        }

        question.Set_Parent_Question_Id(ReadQuestionIdThread(user));

        cout << "Enter question text: ";	// if user entered comma, system fails :)
        string text;
        getline(cin, text);
        getline(cin, text);
        question.Set_Question_Text(text);

        question.Set_From_User_Id(user.Get_User_Id());
        question.Set_To_User_Id(to_user_pair.first);

        // What happens in 2 parallel sessions who asked question?
        // They are given same id. This is wrong handling :)
        question.Set_Question_Id(++last_id);

        questionid_questionobject_map[question.Get_Question_Id()] = question;

        if (question.Get_Parent_Question_Id() == -1)
            questionid_questionidsThead_to_map[question.Get_Question_Id()].push_back(question.Get_Question_Id());
        else
            questionid_questionidsThead_to_map[question.Get_Parent_Question_Id()].push_back(question.Get_Question_Id());
    }

    void FillUserQuestions(User &user) {
        user.questions_id_from_me.clear();
        user.questionid_questionidsThead_to_map.clear();

        for (auto &pair : questionid_questionidsThead_to_map) {	// pair<int, vector<Question>>
            for (auto &question_id : pair.second) {		//  vector<Question>

                // Get the question from the map. & means same in memory, DON'T COPY
                Question &question = questionid_questionobject_map[question_id];

                if (question.Get_From_User_Id() == user.Get_User_Id())
                    user.questions_id_from_me.push_back(question.Get_Question_Id());

                if (question.Get_To_User_Id() == user.Get_User_Id()) {
                    if (question.Get_Parent_Question_Id() == -1)
                        user.questionid_questionidsThead_to_map[question.Get_Question_Id()].push_back(question.Get_Question_Id());
                    else
                        user.questionid_questionidsThead_to_map[question.Get_Parent_Question_Id()].push_back(question.Get_Question_Id());
                }
            }
        }
    }

    void ListFeed() {
        for (auto &pair : questionid_questionobject_map) {
            Question &question = pair.second;

            if (question.Get_Answer_Text() == "")
                continue;

            question.PrintFeedQuestion();
        }
    }

    void PrintUserToQuestions(User &user) {
        cout << "\n";

        if (user.questionid_questionidsThead_to_map.size() == 0)
            cout << "No Questions";

        for (auto &pair : user.questionid_questionidsThead_to_map) {		// pair<int, vector<Question>>
            for (auto &question_id : pair.second) {		//  vector<Question>

                // Get the question from the map. & means same in memory, DON'T COPY
                Question &question = questionid_questionobject_map[question_id];
                question.PrintToQuestion();
            }
        }
        cout << "\n";
    }

    void PrintUserFromQuestions(User &user) {
        cout << "\n";
        if (user.questions_id_from_me.size() == 0)
            cout << "No Questions";

        for (auto &question_id : user.questions_id_from_me) {		//  vector<Question>

            // Get the question from the map. & means same in memory, DON'T COPY
            Question &question = questionid_questionobject_map[question_id];
            question.PrintFromQuestion();
        }
        cout << "\n";
    }

    void DeleteQuestion(User &user) {
        int question_id = ReadQuestionIdAny(user);

        if (question_id == -1)
            return;

        vector<int> ids_to_remove;	// to remove from questionid_questionobject_map

        // Let's see if thread or not. If thread, remove all of it
        if (questionid_questionidsThead_to_map.count(question_id)) { // thread
            ids_to_remove = questionid_questionidsThead_to_map[question_id];
            questionid_questionidsThead_to_map.erase(question_id);
        } else {
            ids_to_remove.push_back(question_id);

            // let's find in which thread to remove. Consistency is important when have multi-view
            for (auto &pair : questionid_questionidsThead_to_map) {
                vector<int> &vec = pair.second;
                for (int pos = 0; pos < (int) vec.size(); ++pos) {
                    if (question_id == vec[pos]) {
                        vec.erase(vec.begin() + pos);
                        break;
                    }
                }
            }

        }

        for (auto id : ids_to_remove) {
            questionid_questionobject_map.erase(id);
        }
    }
};

class UsersManager {
private:
    map<string, User> userame_userobject_map;
    User current_user;
    int last_id;

public:
    UsersManager() {
        last_id = 0;
    }

    void LoadDatabase() {
        last_id = 0;
        userame_userobject_map.clear();

        vector<string> lines = ReadFileLines("18_users.txt");
        for (auto &line : lines) {
            User user(line);
            userame_userobject_map[user.Get_User_Name()] = user;
            last_id = max(last_id, user.Get_User_Id());
        }
    }

    void AccessSystem() {
        int choice = ShowReadMenu( { "Login", "Sign Up" });
        if (choice == 1)
            DoLogin();
        else
            DoSignUp();
    }

    void DoLogin() {
        LoadDatabase();	// in case user added from other parallel run

        while (true) {
            cout << "Enter user name & password: ";
            string w, z;
            cin >> w >> z;
            current_user.Set_Name(w);
            current_user.Set_User_Password(z);

            if (!userame_userobject_map.count(current_user.Get_Name())) {
            cout << "\nInvalid user name or password. Try again\n\n";
            continue;
        }
        User user_exist = userame_userobject_map[current_user.Get_Name()];

        if (current_user.Get_User_Password() != user_exist.Get_User_Password()) {
            cout << "\nInvalid user name or password. Try again\n\n";
            continue;
        }
        current_user = user_exist;
                       break;
    }
}

void DoSignUp() {
        while (true) {
            cout << "Enter user name. (No spaces): ";
            string y;
            cin >> y;
            current_user.Set_User_Name(y);

            if (userame_userobject_map.count(current_user.user_name))
                cout << "Already used. Try again\n";
            else
                break;
        }
        cout << "Enter password: ";
        string a;
        cin >> a;
        current_user.Set_User_Password(a);

        cout << "Enter name: ";
        string b;
        cin >> b;
        current_user.Set_Name(b);

        cout << "Enter email: ";
        string c;
        cin >> c;
        current_user.Set_User_Email(c);

        cout << "Allow anonymous questions? (0 or 1): ";
        cin >> current_user.allow_anonymous_questions;

        // What happens in 2 parallel sessions if they signed up?
        // They are given same id. This is wrong handling :)
        current_user.user_id = ++last_id;
        userame_userobject_map[current_user.user_name] = current_user;

        UpdateDatabase(current_user);
    }

    void ListUsersNamesIds() {
        for (auto &pair : userame_userobject_map)
            cout << "ID: " << pair.second.user_id << "\t\tName: " << pair.second.name << "\n";
    }

    pair<int, int> ReadUserId() {
        int user_id;
        cout << "Enter User id or -1 to cancel: ";
        cin >> user_id;

        if (user_id == -1)
            return make_pair(-1, -1);

        for (auto &pair : userame_userobject_map) {
            if (pair.second.user_id == user_id)
                return make_pair(user_id, pair.second.allow_anonymous_questions);
        }

        cout << "Invalid User ID. Try again\n";
        return ReadUserId();
    }

    void UpdateDatabase(User &user) {
        string line = user.ToString();
        vector<string> lines(1, line);
        WriteFileLines("18_users.txt", lines);
    }
};

class AskMeSystem {
private:
    UsersManager users_manager;
    QuestionsManager questions_manager;

public:
    void LoadDatabase(bool fill_user_questions = false) {
        users_manager.LoadDatabase();
        questions_manager.LoadDatabase();

        if (fill_user_questions)	// first time, waiting for login
            questions_manager.FillUserQuestions(users_manager.current_user);
    }

    void run() {
        LoadDatabase();
        users_manager.AccessSystem();
        questions_manager.FillUserQuestions(users_manager.current_user);

        vector<string> menu;
        menu.push_back("Print Questions To Me");
        menu.push_back("Print Questions From Me");
        menu.push_back("Answer Question");
        menu.push_back("Delete Question");
        menu.push_back("Ask Question");
        menu.push_back("List System Users");
        menu.push_back("Feed");
        menu.push_back("Logout");

        while (true) {
            int choice = ShowReadMenu(menu);
            LoadDatabase(true);

            if (choice == 1)
                questions_manager.PrintUserToQuestions(users_manager.current_user);
            else if (choice == 2)
                questions_manager.PrintUserFromQuestions(users_manager.current_user);
            else if (choice == 3) {
                questions_manager.AnswerQuestion(users_manager.current_user);
                questions_manager.UpdateDatabase();
            } else if (choice == 4) {
                questions_manager.DeleteQuestion(users_manager.current_user);
                // Let's build again (just easier, but slow)
                questions_manager.FillUserQuestions(users_manager.current_user);
                questions_manager.UpdateDatabase();
            } else if (choice == 5) {
                pair<int, int> to_user_pair = users_manager.ReadUserId();
                if (to_user_pair.first != -1) {
                    questions_manager.AskQuestion(users_manager.current_user, to_user_pair);
                    questions_manager.UpdateDatabase();
                }
            } else if (choice == 6)
                users_manager.ListUsersNamesIds();
            else if (choice == 7)
                questions_manager.ListFeed();
            else
                break;
        }
        run();	// Restart again
    }
};

int main() {
    AskMeSystem service;
    service.run();

    return 0;
}
