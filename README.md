# 🩺 Doctor Appointment Multi-Agent System

A sophisticated multi-agent system built with LangChain and LangGraph for managing doctor appointments. The system uses specialized AI agents to handle information queries and booking operations with a user-friendly Streamlit interface.

## 🌟 Features

- **Multi-Agent Architecture**: Specialized agents for different tasks
- **Smart Routing**: Automatic routing between information and booking agents
- **Real-time Availability**: Check doctor availability from CSV data
- **Appointment Management**: Book, cancel, and reschedule appointments
- **User-Friendly Interface**: Clean Streamlit web interface
- **Robust Error Handling**: Prevents infinite loops and handles errors gracefully

## 🏗️ System Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Streamlit UI  │───▶│   FastAPI Server │───▶│  Multi-Agent    │
│                 │    │                  │    │  System         │
│ • User Input    │    │ • REST API       │    │ • Supervisor    │
│ • Results       │    │ • Request Handle │    │ • Information   │
│ • Error Display │    │ • Response Format│    │ • Booking       │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### Agent Types

1. **Supervisor Agent**: Routes queries to appropriate specialized agents
2. **Information Agent**: Handles availability checks and general queries
3. **Booking Agent**: Manages appointment booking, cancellation, and rescheduling

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- HuggingFace API Key (free at [huggingface.co](https://huggingface.co/settings/tokens))

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd doctor-appointment-multiagent
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   # Copy the template
   copy env_template.txt .env
   
   # Edit .env and add your HuggingFace API key
   HF_API_KEY=your_actual_api_key_here
   ```

### Running the Application

#### Option 1: Using the Startup Script (Recommended)
```bash
python start_app.py
```

#### Option 2: Manual Start
```bash
# Terminal 1: Start FastAPI server
uvicorn main:app --host 127.0.0.1 --port 8003 --reload

# Terminal 2: Start Streamlit app
streamlit run streamlit_ui.py
```

## 📱 Usage

### Access the Application

1. **Streamlit UI**: Open [http://localhost:8501](http://localhost:8501)
2. **API Endpoint**: [http://127.0.0.1:8003/docs](http://127.0.0.1:8003/docs) (FastAPI docs)

### Example Queries

#### Information Queries
```
Can you check if a dentist is available tomorrow at 10 AM?
Is Dr. John Doe available on 15-08-2024?
What dentists are available for general_dentist specialization on 20-08-2024?
```

#### Booking Queries
```
Book an appointment with Dr. Sarah Wilson on 20-08-2024 at 14:30, my ID is 1000055
Cancel my appointment with Dr. Jane Smith on 16-08-2024 at 10:00, ID 1000055
Reschedule my appointment from 17-08-2024 15:30 to 19-08-2024 16:00 with Dr. Emily Johnson, ID 1000055
```

## 📁 Project Structure

```
doctor-appointment-multiagent/
├── agent.py                 # Main agent system with supervisor and specialized agents
├── main.py                  # FastAPI server and API endpoints
├── streamlit_ui.py          # Streamlit user interface
├── start_app.py             # Startup script for easy deployment
├── requirements.txt         # Python dependencies
├── env_template.txt         # Environment variables template
├── data/
│   └── doctor_availability.csv  # Doctor availability data
├── data_models/
│   └── models.py            # Pydantic models for data validation
├── toolkit/
│   └── toolkits.py          # Tools for availability checking and booking
├── prompt_library/
│   └── prompt.py            # System prompts for agents
└── utils/
    └── llms.py              # LLM configuration and setup
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file with:
```env
HF_API_KEY=your_huggingface_api_key_here
```

### Data Configuration

The system uses `data/doctor_availability.csv` with the following structure:
- `date_slot`: Date and time (DD-MM-YYYY HH:MM)
- `specialization`: Doctor specialization
- `doctor_name`: Doctor's name
- `is_available`: Boolean availability status
- `patient_to_attend`: Patient ID if booked

### Available Specializations

- `general_dentist`
- `cosmetic_dentist`
- `prosthodontist`
- `pediatric_dentist`
- `emergency_dentist`
- `oral_surgeon`
- `orthodontist`

## 🛠️ Development

### Adding New Features

1. **New Tools**: Add functions in `toolkit/toolkits.py`
2. **New Agents**: Extend the agent system in `agent.py`
3. **New Data Models**: Add Pydantic models in `data_models/models.py`

### Testing

```bash
# Test the tools
python -c "
from toolkit.toolkits import check_availability_by_specialization
from data_models.models import DateModel
result = check_availability_by_specialization.invoke({
    'desired_date': DateModel(date='15-08-2024'),
    'specialization': 'general_dentist'
})
print(result)
"
```

## 🐛 Troubleshooting

### Common Issues

1. **500 Internal Server Error**
   - Check if `.env` file exists with valid `HF_API_KEY`
   - Ensure all dependencies are installed
   - Verify CSV file path is correct

2. **Agent Loop Issues**
   - System automatically prevents infinite loops (max 3 turns)
   - Check logs for conversation flow

3. **Tool Not Working**
   - Verify CSV file exists and has correct format
   - Check date format (DD-MM-YYYY)
   - Ensure doctor names match CSV data

### Debug Mode

Enable debug logging by setting:
```python
logging.basicConfig(level=logging.DEBUG)
```

## 📊 API Documentation

### Endpoints

- `POST /execute`: Execute agent workflow
  ```json
  {
    "id_number": 1000055,
    "messages": "Can you check if a dentist is available tomorrow at 10 AM?"
  }
  ```

### Response Format
```json
{
  "messages": ["Agent response messages"],
  "next": "information_node|booking_node|FINISH",
  "current_reasoning": "Agent reasoning for the decision"
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with [LangChain](https://langchain.com/) and [LangGraph](https://langchain.com/langgraph)
- UI powered by [Streamlit](https://streamlit.io/)
- API built with [FastAPI](https://fastapi.tiangolo.com/)
- LLM powered by [HuggingFace](https://huggingface.co/)

## 📞 Support

For issues and questions:
1. Check the troubleshooting section
2. Review the logs for error details
3. Open an issue on GitHub

---

**Happy Appointment Booking! 🩺✨**# doctor-appointment_multiagent
