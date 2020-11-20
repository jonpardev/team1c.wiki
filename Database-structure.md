* Survey
  * _id
  * title: String
  * createdUser: String; _id of User who created the survey
  * expiryDate: ???; the date that the Survey will be exposed
  * questions: Array;
    * question
    * q_order
    * type; [short]; can be added when we develop more type feature
    * option
    * o_order

* User
  * _id
  * username: String
  * password or hash/salt
  * role: [User|Admin]
  * email: String