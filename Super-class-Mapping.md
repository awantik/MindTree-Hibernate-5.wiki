SuperBook -> BookSuperClass -> ComputerBook

* SuperBook & BookSuperClass is marked with @MappedSuperclass
* ComputerBook is annotated with @Entity

##Note
* Any member of the class that you don't want to hibernate, mark it transient. 