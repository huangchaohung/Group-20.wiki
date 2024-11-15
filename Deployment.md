## API Documentation

### Endpoints
- `/predict`: Accepts customer data for conversion likelihood prediction.

### Request/Response Formats
- **Request**: JSON with customer attributes.
- **Response**: JSON with predicted conversion probability.

### Usage Examples
- Sample code for calling the API and interpreting responses.

## Instructions for Running the Docker Container
1. **Build the Docker Image**:  
   Ensure Docker is installed and running on your machine. Then, in the project root, build the Docker image:
   ```bash
   docker build -t bank-marketing-ai -f Dockerfile .
   ```

2. **Run the Docker Container**:  
   Use the following command to run the container, specifying port `5000` (as per the `EXPOSE` statement in the Dockerfile):
   ```bash
   docker run -p 5000:5000 bank-marketing-ai
   ```

3. **Access the Application**:  
   Once the container is running, you can access the application API at `http://localhost:5000`. Use this URL in a browser or with a tool like Postman to test the endpoints.