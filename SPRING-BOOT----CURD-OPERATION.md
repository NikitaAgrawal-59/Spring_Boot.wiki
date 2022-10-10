C - Create
U - Update
R - Read
D - Delete

This can be achieve in multiple ways, like:

**CrudRepository**
This is an Interface
Spring boot provides an Interface which contains methods for CURD Operation
For Using this we need to create an Interface which will implements this interface 
public interface CrudRepository<T,ID> extends Repository<T,ID> 

T -> is the Domain for which we need to do the CURD operation
ID -> is the type of the id of the entity that repository manages.

public interface StudentRepository extends CrudRepository<Student, Integer>  
{  
}  

**Spring Boot JpaRepository**

JpaRepository provides JPA related methods such as flushing, persistence context, and deletes a record in a batch
paRepository extends both CrudRepository and PagingAndSortingRepository.

Repository - -> CrudRepository --> agingAndSortingRepository --> JpaRepository



