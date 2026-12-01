# Retrieval-Augmented-Generation-Pipeline---PlayBook

# Environment Setup

## Setting up VENV files

```bash
python -m venv venv
```

## Activating the VENV

```powershell
.\venv\Scripts\Activate.ps1
```

## Common Windows Error Fix (PowerShell Execution Policy)

Agar PowerShell mein `Activate.ps1` chalane par *running scripts is disabled on this system* error aaye, to sirf current user ke liye policy allow karein:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Installing Dependencies

```python
pip install langchain langchain-community langchain-text-splitters langchain-google-genai langchain-groq langchain-chroma python-dotenv
```

## Ingestion Pipeline

### Import Some Modules

```python
import os
from langchain_community.document_loaders import TextLoader, DirectoryLoader
from langchain_text_splitters import CharacterTextSplitter
from langchain_chroma import Chroma
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from langchain_community.embeddings.fastembed import FastEmbedEmbeddings
from dotenv import load_dotenv

load_dotenv()
```

### Document Loader Function

```python
def load_documents(docs_path="docs"):
    """Load all the text file from the directory"""
    print(f"Loading Documents from {docs_path}...")

    #Checks if docs directory exists
    if not os.path.exists(docs_path):
        raise FileNotFoundError(f"The directory {docs_path} does not exist. Please create it and add your company files there.")

    #Load all the .txt files from the docs directory

    loader = DirectoryLoader(
        path = docs_path,
        glob="*txt",
        loader_cls=TextLoader,
        loader_kwargs={'encoding': 'utf-8'}
    )

    documents = loader.load()

    if len(documents)==0:
        raise FileNotFoundError(f"In the directory {docs_path} there is no any file in .txt format!")

    for i,doc in enumerate(documents[:2]):
        print(f"\nDocument {i+1} : ")
        print(f"Source : {doc.metadata['source']}")
        print(f"Content Length : {len(doc.page_content)}")
        print(f"Content Preview : {doc.page_content[:100]}...")
        print(f"Metadata : {doc.metadata}")

    return documents
```

#### Check if docs directory exists

```python
if not os.path.exists(docs_path):
        raise FileNotFoundError(f"The directory {docs_path} does not exist. Please create it and add your company files there.")
```

#### Load all the .txt files from the docs directory

```python
loader = DirectoryLoader(
        path = docs_path,
        glob="*txt",
        loader_cls=TextLoader,
        loader_kwargs={'encoding': 'utf-8'}
    )

    documents = loader.load()
```

### Split Document function

```python
def split_documents(documents,chunk_size=800,chunk_overlap=0):
    """Splitting the Documents into the smaller chunks"""
    print("Splitting Documnets into Chunks")


    text_splitter = CharacterTextSplitter(
        chunk_size=chunk_size,
        chunk_overlap=chunk_overlap
    )

    chunks = text_splitter.split_documents(documents)

    if chunks:

        for i,chunk in enumerate(chunks[:5]):
            print(f"\n----Chunk {i+1}")
            print(f"Source : {chunk.metadata['source']}")
            print(f"Length : {len(chunk.page_content)} characters")
            print(f"Content : ")
            print(chunk.page_content)
            print("-"*50)


        if (len(chunks)>5):
            print(f"\n... and {len(chunks) - 5 } more chunks")

        return chunks
```

### Create Vector Store Function

```python
def create_vector_store(chunks,persist_directory="db/chroma_db"):
    """Create and persist ChromaDB vector store"""
    print("Creating embeddings and store in ChromaDB")

    embeddings = FastEmbedEmbeddings(model_name="BAAI/bge-small-en-v1.5")

    vectorstore= Chroma.from_documents(
        documents=chunks,
        embedding=embeddings,
        persist_directory=persist_directory,
        collection_metadata={"hnsw:space":"cosine"}
    )

    print("-----Finished Creating Vector Store-----")

    print(f"Vector store created and saved to {persist_directory}")


    return vectorstore
```

### Final and End CODE

```python
def main():
    print("Hello World")

    # 1.Loading the files
    documents = load_documents(docs_path="docs")
    # 2.Chunking the files
    chunks = split_documents(documents)
    # 3.Embedding and Storing in Vector DB
    vectorstore = create_vector_store(chunks)

if __name__=="__main__":
    main()
```

## Ingestion Pipeline Completed

## Retrieval Pipeline

```python
from langchain_chroma import Chroma
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from langchain_community.embeddings.fastembed import FastEmbedEmbeddings
from dotenv import load_dotenv
load_dotenv()

#chunkking aspects with semantic chunkingh
persistant_directory="db/chroma_db" #fuck you 

#Load embeddings and vector store
embeddings = FastEmbedEmbeddings(model_name="BAAI/bge-small-en-v1.5")


db = Chroma(
    persist_directory=persistant_directory,
    embedding_function=embeddings,
    collection_metadata={"hnsw:space":"cosine"}
)

#Search for relevant documents
query = "Who was the founder of Microsoft?"

retriever = db.as_retriever(search_kwargs={"k":3})

# retriever = db.as_retriever(
#     search_type = "similarity_score_threshold",
#     search_kwargs = {
#         "k":3,
#         "score_threshold":0.3 #only return chunks with cosine similarity >=0.3
#     }
# )

relevant_docs = retriever.invoke(query)
print(f"User Query : {query}")

#Display results
print("-----Context-----")
for i,doc in enumerate(relevant_docs,1):
    print(f"Document {i}:\n{doc.page_content}\n")

```

import the below modules and libraries

```python
from langchain_chroma import Chroma
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from langchain_community.embeddings.fastembed import FastEmbedEmbeddings
from dotenv import load_dotenv
load_dotenv()
```

### Load Embeddings and Vector Store


```python
#chunkking aspects with semantic chunking
persistant_directory="db/chroma_db"

#Load embeddings and vector store
embeddings = FastEmbedEmbeddings(model_name="BAAI/bge-small-en-v1.5")


db = Chroma(
    persist_directory=persistant_directory,
    embedding_function=embeddings,
    collection_metadata={"hnsw:space":"cosine"}
)
```

Searching the relevant chunks from the documents

```python
#Search for relevant documents
query = "Who was the founder of Microsoft?"

retriever = db.as_retriever(search_kwargs={"k":3})

# retriever = db.as_retriever(
#     search_type = "similarity_score_threshold",
#     search_kwargs = {
#         "k":3,
#         "score_threshold":0.3 #only return chunks with cosine similarity >=0.3
#     }
# )
```

## Final Code

```python
relevant_docs = retriever.invoke(query)
print(f"User Query : {query}")

#Display results
print("-----Context-----")
for i,doc in enumerate(relevant_docs,1):
    print(f"Document {i}:\n{doc.page_content}\n")


```

## Answer Generation Pipeline

Installing FastEmbed for Embedding the chunks of documents:

```bash
pip install fastembed langchain-community
```

Import the modules along with FastEmbedEmbeddings

```python
from langchain_chroma import Chroma
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_community.embeddings.fastembed import FastEmbedEmbeddings
from langchain_core.messages import HumanMessage,AIMessage,SystemMessage
from dotenv import load_dotenv
load_dotenv()
```


```python
from langchain_chroma import Chroma
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_community.embeddings.fastembed import FastEmbedEmbeddings
from langchain_core.messages import HumanMessage,AIMessage,SystemMessage
from dotenv import load_dotenv
load_dotenv()


persistant_directory="db/chroma_db"

#Load embeddings and vector store
embeddings = FastEmbedEmbeddings(model_name="BAAI/bge-small-en-v1.5")


db = Chroma(
    persist_directory=persistant_directory,
    embedding_function=embeddings,
    collection_metadata={"hnsw:space":"cosine"}
)

#Search for relevant documents
query = "who is Narendra Modi?"

retriever = db.as_retriever(search_kwargs={"k":3})

# retriever = db.as_retriever(
#     search_type = "similarity_score_threshold",
#     search_kwargs = {
#         "k":3,
#         "score_threshold":0.3 #only return chunks with cosine similarity >=0.3
#     }
# )

relevant_docs = retriever.invoke(query)
print(f"User Query : {query}")

#Display results
print("-----Context-----")
for i,doc in enumerate(relevant_docs,1):
    print(f"Document {i}:\n{doc.page_content}\n")

#Combine the query and relevant document contents
combined_input = f"""Based on the following statement, answer the following question: {query}

Documents:
{chr(10).join([f"- {doc.page_content}" for doc in relevant_docs])}

please provide a clear, helpful answer using only the information from these document. Idf you can't find the answer in the documents, say "I don't have enough  information to answer the question based on the provided documents...!"

"""
#Create a ChatGoogleGenerativeAI model

model = ChatGoogleGenerativeAI(
    model="gemini-2.5-flash"
)

#Define the messages for the model
messages = [
    SystemMessage(content="You are a helpful assistant"),
    HumanMessage(content=combined_input)
]


#Invoke the model with the combined Input
result = model.invoke(messages)

#Display the full result and content only
print("\n-----Generated Response-----")
#print("Full result:")
#print(result)
print("Content only:")
print(result.content)

```

Here the pipeline for the answer generation also completed!

## History Aware Generation

> Here we built the pipeline for adding the memory such that the AI would reponse with the past convo
> It would be the final stage of building the actual working RAG

```python
# Load environment variables
load_dotenv()

# Connect to your document database
persistent_directory = "db/chroma_db"
embeddings = FastEmbedEmbeddings(model_name="BAAI/bge-small-en-v1.5")
db = Chroma(persist_directory=persistent_directory, embedding_function=embeddings)

# Set up AI model
model = ChatGroq(model="openai/gpt-oss-120b")

# Store our conversation as messages
chat_history = []

def ask_question(user_question):
    print(f"\n--- You asked: {user_question} ---")

    # Step 1: Make the question clear using conversation history
    if chat_history:
        # Ask AI to make the question standalone
        messages = [
            SystemMessage(content="Given the chat history, rewrite the new question to be standalone and searchable. Just return the rewritten question."),
        ] + chat_history + [
            HumanMessage(content=f"New question: {user_question}")
        ]

        result = model.invoke(messages)

        #how are the exact work flow
        search_question = result.content.strip()
        print(f"Searching for: {search_question}")
    else:
        search_question = user_question

    # Step 2: Find relevant documents
    retriever = db.as_retriever(search_kwargs={"k": 3})
    docs = retriever.invoke(search_question)

    print(f"Found {len(docs)} relevant documents:")
    for i, doc in enumerate(docs, 1):
        # Show first 2 lines of each document
        lines = doc.page_content.split('\n')[:2]
        preview = '\n'.join(lines)
        print(f"  Doc {i}: {preview}...")

    # Step 3: Create final prompt
    combined_input = f"""Based on the following documents, please answer this question: {user_question}

    Documents:
    {"\n".join([f"- {doc.page_content}" for doc in docs])}

    Please provide a clear, helpful answer using only the information from these documents. If you can't find the answer in the documents, say "I don't have enough information to answer that question based on the provided documents."
    """

    # Step 4: Get the answer
    messages = [
        SystemMessage(content="You are a helpful assistant that answers questions based on provided documents and conversation history."),
    ] + chat_history + [
        HumanMessage(content=combined_input)
    ]

    result = model.invoke(messages)
    answer = result.content

    # Step 5: Remember this conversation
    chat_history.append(HumanMessage(content=user_question))
    chat_history.append(AIMessage(content=answer))

    print(f"Answer: {answer}")
    return answer

# Simple chat loop
def start_chat():
    print("Ask me questions! Type 'quit' to exit.")

    while True:
        question = input("\nYour question: ")

        if question.lower() == 'quit':
            print("Goodbye!")
            break

        ask_question(question)

if __name__ == "__main__":
    start_chat()
```

## Here You Created the Whole working and string & basic RAG (Retrieval Augmented Generation - Pipeline)
