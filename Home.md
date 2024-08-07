# Welcome to the Doc-Connect-HealthCareApplication wiki!

## Object-Oriented Programming Principles

### 1. Inheritance

Inheritance is used extensively to promote code reuse and establish a clear hierarchy within the application. The Person class serves as a base class for both Doctor and Patient classes, encapsulating common attributes like name and contactNumber. This hierarchical relationship simplifies the management of shared properties and behaviors.

public class Person {
    private String name;
    private String contactNumber;

    public Person(String name, String contactNumber) {
        this.name = name;
        this.contactNumber = contactNumber;
    }
    // getters and setters
}

public class Doctor extends Person {
    private int doctorID;
    private String birthday;
    private String specialization;
    private ArrayList<Date> availabilities;
    private HashMap<Date, ArrayList<Appointment>> allAppointments;
    
    public Doctor(int doctorID, String name, String birthday, String specialization, String contactNumber) {
        super(name, contactNumber);
        this.doctorID = doctorID;
        this.birthday = birthday;
        this.specialization = specialization;
        this.availabilities = new ArrayList<>();
        this.allAppointments = new HashMap<>();
    }
    // additional methods
}

public class Patient extends Person {
    private String patientID;

    public Patient(String patientID, String name, String contactNumber) {
        super(name, contactNumber);
        this.patientID = patientID;
    }
    // additional methods
}

### 2. Abstraction

Abstraction is implemented through the use of abstract classes and methods. The Appointment class serves as an abstract base class for specific types of appointments, such as GeneralAppointment and ReferralAppointment. This approach allows for the definition of common properties and methods, while delegating the implementation of specific details to the subclasses.

public abstract class Appointment {
    private Doctor doctor;
    private Patient patient;
    private Date date;
    private String time;

    public Appointment(Doctor doctor, Patient patient, Date date, String time) {
        this.doctor = doctor;
        this.patient = patient;
        this.date = date;
        this.time = time;
    }
    // getters and setters
}

public class GeneralAppointment extends Appointment {
    private String patientNotes;

    public GeneralAppointment(Doctor doctor, Patient patient, Date date, String time, String patientNotes) {
        super(doctor, patient, date, time);
        this.patientNotes = patientNotes;
    }
    // additional methods
}

public class ReferralAppointment extends Appointment {
    private Doctor referralDoctor;
    private String notes;

    public ReferralAppointment(Doctor doctor, Patient patient, Date date, String time, Doctor referralDoctor, String notes) {
        super(doctor, patient, date, time);
        this.referralDoctor = referralDoctor;
        this.notes = notes;
    }
    // additional methods
}

### 3. Polymorphism

Polymorphism is leveraged through method overriding, allowing different types of appointments to be handled in a uniform manner. The Controller class uses polymorphism to manage appointments, ensuring that specific behavior is executed depending on the appointment type.

public static void bookAppointment() {
    // code to book an appointment
    if (appointmentType.equals("G")) {
        GeneralAppointment appointment = new GeneralAppointment(selectedDoctor, selectedPatient, appointmentDate, appTime, patientNotes);
        selectedDoctor.setAppAppointment(appointment, appointmentDate);
    } else if (appointmentType.equals("R")) {
        ReferralAppointment appointment = new ReferralAppointment(selectedDoctor, selectedPatient, appointmentDate, appTime, referralDoctor, notes);
        selectedDoctor.setAppAppointment(appointment, appointmentDate);
    }
}

### 4. Encapsulation

Encapsulation is achieved by restricting direct access to the properties of classes and exposing them through public methods. This ensures that the internal state of an object is protected from unauthorized access and modification, promoting data integrity and security.

public class Doctor extends Person {
    private int doctorID;
    private String birthday;
    private String specialization;
    private ArrayList<Date> availabilities;
    private HashMap<Date, ArrayList<Appointment>> allAppointments;

    // getters and setters

    public int getDoctorId() {
        return doctorID;
    }

    public void setDoctorId(int doctorID) {
        this.doctorID = doctorID;
    }
    
    public String getBirthday() {
        return birthday;
    }

    public void setBirthday(String birthday) {
        this.birthday = birthday;
    }

    public String getSpecialization() {
        return specialization;
    }

    public void setSpecialization(String specialization) {
        this.specialization = specialization;
    }

    public ArrayList<Date> getAvailabilities() {
        return availabilities;
    }

    public void setAvailability(Date availableDate) {
        this.availabilities.add(availableDate);
    }

    public HashMap<Date, ArrayList<Appointment>> getAllAppointments() {
        return allAppointments;
    }

    public void setAppAppointment(Appointment appointment, Date date) {
        ArrayList<Appointment> currentAppointments = this.allAppointments.get(date);
        if (currentAppointments == null) {
            currentAppointments = new ArrayList<>();
            this.allAppointments.put(date, currentAppointments);
        }
        currentAppointments.add(appointment);
    }
}

## Conclusion

The Doc-Connect Healthcare Application is a testament to the power and flexibility of object-oriented programming. By leveraging inheritance, abstraction, polymorphism, and encapsulation, the application provides a scalable and maintainable solution for managing healthcare interactions. This project highlights the proficiency in OOP concepts and their application in real-world scenarios. The features and design principles ensure that the Doc-Connect Healthcare Application is not only functional but also adaptable to future needs and enhancements.
