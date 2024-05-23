class ThreadPool {
private:
    struct InternalData {
	    using Task = std::function<void()>;
		std::mutex mutex_;
		std::condition_variable condition_;
		bool stop_ = false;
		std::queue<Task> task_;
	};
public:
    explicit ThreadPool(size_t cont = COUNT) :
	    data_(nullptr), count_(count)
	{}
	ThreadPool(ThreadPool &&) = default;
	~ThreadPool(){
	    if(data_) {
		    {
			    std::lock_guard<std::mutex> lk(data_->mutex_);
				data_->stop_ = true;
			}
			data_->condition_.notify_all();
		}
	}
private:
    std::shared_ptr<InternalData> data_;
	const size_t count_;
private:
    static const size_t COUNT = 8;
};



void init()
{
    data_ = std::make_shared<InternalData>();
	for (size_t i = 0; i < count_; i++) 
	{
	    std::thread([data = data_, i]) {
		std::unique_lock<std::mutex> lk(data->mutex_);
		for(;;) {
		   if(!data->tasks_.empty()) {
		   auto current = std::move(data->tasks_.front());
		   data->tasks_.pop();
		   lk.unlock();
		   current();
		   lk.lock();
		} else if (data->stop_) {
		    break;
		} else {
		    data->condition_.wait(lk);
		}
	}
	}).detach();
}
}


template<class F>
void commit(F &&task) {
    {
	    std::lock_guard<std::mutex>lk(data->mutex_);
		data_->tasks_.emplace(std::forward<F>(task));
	}
	data_->condition_.notify_one();
}